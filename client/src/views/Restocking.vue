<template>
  <div class="restocking">
    <div class="page-header">
      <h2>Restocking</h2>
      <p>Recommend items to restock based on demand forecasts and your available budget.</p>
    </div>

    <!-- Success banner: shown after a successful order placement -->
    <div v-if="successMessage" class="success-banner">
      <span>{{ successMessage }}</span>
      <button class="dismiss-btn" @click="successMessage = null">&times;</button>
    </div>

    <!-- Error banner for order placement failures -->
    <div v-if="placeError" class="error">{{ placeError }}</div>

    <div v-if="loading" class="loading">Loading...</div>
    <div v-else-if="error" class="error">{{ error }}</div>
    <div v-else>
      <!-- Budget Controls card -->
      <div class="card controls-card">
        <div class="controls-row">
          <div class="control-group">
            <label class="control-label">Budget</label>
            <div class="budget-value">{{ currencySymbol }}{{ budget.toLocaleString() }}</div>
            <!-- Full-width slider spanning the card -->
            <input
              type="range"
              min="1000"
              max="500000"
              step="1000"
              v-model.number="budget"
              class="budget-slider"
            />
            <div class="slider-range-labels">
              <span>{{ currencySymbol }}1,000</span>
              <span>{{ currencySymbol }}500,000</span>
            </div>
          </div>

          <div class="control-group lead-time-group">
            <label class="control-label">Lead Time</label>
            <div class="lead-time-options">
              <button
                v-for="days in [3, 7, 14]"
                :key="days"
                :class="['lead-time-btn', { active: leadTime === days }]"
                @click="leadTime = days"
              >
                {{ days }} days
              </button>
            </div>
          </div>
        </div>
      </div>

      <!-- Recommended Items card -->
      <div class="card">
        <div class="card-header">
          <h3 class="card-title">Recommended Items ({{ recommendedItems.length }})</h3>
        </div>

        <div v-if="recommendedItems.length === 0" class="empty-state">
          No items fit within the current budget.
        </div>

        <div v-else class="table-container">
          <table>
            <thead>
              <tr>
                <th>SKU</th>
                <th>Item Name</th>
                <th>Trend</th>
                <th>Forecasted Demand</th>
                <th>Qty to Order</th>
                <th>Unit Cost</th>
                <th>Subtotal</th>
              </tr>
            </thead>
            <tbody>
              <tr v-for="item in recommendedItems" :key="item.item_sku">
                <td><strong>{{ item.item_sku }}</strong></td>
                <td>{{ item.item_name }}</td>
                <td>
                  <span :class="['badge', item.trend]">
                    {{ capitalize(item.trend) }}
                  </span>
                </td>
                <td>{{ item.forecasted_demand }}</td>
                <td><strong>{{ item.qty }}</strong></td>
                <td>{{ currencySymbol }}{{ item.unit_cost.toFixed(2) }}</td>
                <td><strong>{{ currencySymbol }}{{ item.subtotal.toLocaleString(undefined, { minimumFractionDigits: 2, maximumFractionDigits: 2 }) }}</strong></td>
              </tr>
            </tbody>
          </table>
        </div>

        <div class="recommendation-footer">
          <span>Total Estimated Cost: <strong>{{ currencySymbol }}{{ totalCost.toLocaleString(undefined, { minimumFractionDigits: 2, maximumFractionDigits: 2 }) }}</strong></span>
          <span>Budget Remaining: <strong>{{ currencySymbol }}{{ budgetRemaining.toLocaleString(undefined, { minimumFractionDigits: 2, maximumFractionDigits: 2 }) }}</strong></span>
        </div>

        <div class="place-order-row">
          <button
            class="place-order-btn"
            :disabled="recommendedItems.length === 0 || placing"
            @click="placeOrder"
          >
            {{ placing ? 'Placing Order...' : 'Place Order' }}
          </button>
        </div>
      </div>
    </div>
  </div>
</template>

<script>
import { ref, computed, onMounted } from 'vue'
import { api } from '../api'
import { useI18n } from '../composables/useI18n'

export default {
  name: 'Restocking',
  setup() {
    const { currentCurrency } = useI18n()

    // Currency symbol derived from locale — mirrors pattern in Inventory.vue
    const currencySymbol = computed(() => {
      return currentCurrency.value === 'JPY' ? '¥' : '$'
    })

    // --- Refs ---
    const budget = ref(50000)
    const leadTime = ref(7)
    const allForecasts = ref([])
    const inventoryItems = ref([])
    const loading = ref(true)
    const error = ref(null)
    const placing = ref(false)
    const successMessage = ref(null)
    const placeError = ref(null)

    // --- Data loading ---
    const loadData = async () => {
      loading.value = true
      error.value = null
      try {
        // Fetch forecasts and full inventory in parallel — no filters needed
        const [forecastsData, inventoryData] = await Promise.all([
          api.getDemandForecasts(),
          api.getInventory({})
        ])
        allForecasts.value = forecastsData
        inventoryItems.value = inventoryData
      } catch (err) {
        error.value = 'Failed to load restocking data: ' + err.message
        console.error(err)
      } finally {
        loading.value = false
      }
    }

    // --- Computed: greedy budget-allocation algorithm ---
    const recommendedItems = computed(() => {
      // Build a SKU → unit_cost lookup from inventory
      const costBySku = {}
      inventoryItems.value.forEach(inv => {
        costBySku[inv.sku] = inv.unit_cost
      })

      // Attach priority score and unit cost to each forecast item
      const scored = allForecasts.value.map(f => {
        const unit_cost = costBySku[f.item_sku] ?? 50
        // Increasing-trend items get a 20% boost in priority — drives more urgent restocking
        const priority_score = f.forecasted_demand * (f.trend === 'increasing' ? 1.2 : 1.0)
        return { ...f, unit_cost, priority_score }
      })

      // Sort highest priority first
      scored.sort((a, b) => b.priority_score - a.priority_score)

      // Greedy allocation: fill budget from highest-priority items down
      let remaining = budget.value
      const recommendations = []

      for (const item of scored) {
        if (remaining <= 0) break

        const max_qty = Math.floor(remaining / item.unit_cost)
        if (max_qty === 0) continue

        // Never order more than forecasted demand
        const qty = Math.min(item.forecasted_demand, max_qty)
        const subtotal = qty * item.unit_cost

        recommendations.push({ ...item, qty, subtotal })
        remaining -= subtotal

        if (remaining === 0) break
      }

      return recommendations
    })

    // Sum of all subtotals in the current recommendation list
    const totalCost = computed(() =>
      recommendedItems.value.reduce((sum, item) => sum + item.subtotal, 0)
    )

    // How much of the budget is still unallocated
    const budgetRemaining = computed(() => budget.value - totalCost.value)

    // --- Place Order handler ---
    const placeOrder = async () => {
      placing.value = true
      placeError.value = null
      successMessage.value = null

      try {
        const items = recommendedItems.value.map(i => ({
          sku: i.item_sku,
          name: i.item_name,
          quantity: i.qty,
          unit_price: i.unit_cost
        }))

        const result = await api.placeRestockingOrder({
          items,
          lead_time_days: leadTime.value,
          total_value: totalCost.value
        })

        // Display dismissible success banner with the returned order number
        successMessage.value = `Order placed successfully! Order number: ${result.order_number}`
      } catch (err) {
        placeError.value = 'Failed to place order: ' + (err.response?.data?.detail || err.message)
        console.error(err)
      } finally {
        placing.value = false
      }
    }

    // Capitalise the first character of a trend string (e.g. "increasing" → "Increasing")
    const capitalize = (str) => str.charAt(0).toUpperCase() + str.slice(1)

    onMounted(loadData)

    return {
      currencySymbol,
      budget,
      leadTime,
      loading,
      error,
      placing,
      successMessage,
      placeError,
      recommendedItems,
      totalCost,
      budgetRemaining,
      placeOrder,
      capitalize
    }
  }
}
</script>

<style scoped>
.restocking {
  /* Inherits .main-content padding from App.vue */
}

/* ── Success banner ────────────────────────────────────────────── */
.success-banner {
  background: #d1fae5;
  border: 1px solid #6ee7b7;
  color: #065f46;
  padding: 1rem;
  border-radius: 8px;
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 1rem;
}

.dismiss-btn {
  background: transparent;
  border: none;
  font-size: 1.25rem;
  line-height: 1;
  color: #065f46;
  cursor: pointer;
  padding: 0 0.25rem;
  opacity: 0.7;
  transition: opacity 0.2s;
}

.dismiss-btn:hover {
  opacity: 1;
}

/* ── Budget Controls card ──────────────────────────────────────── */
.controls-card {
  margin-bottom: 1.25rem;
}

.controls-row {
  display: flex;
  gap: 3rem;
  align-items: flex-start;
  flex-wrap: wrap;
}

.control-group {
  display: flex;
  flex-direction: column;
  gap: 0.5rem;
  flex: 1;
  min-width: 220px;
}

.control-label {
  font-size: 0.75rem;
  font-weight: 600;
  color: #475569;
  text-transform: uppercase;
  letter-spacing: 0.05em;
}

.budget-value {
  font-size: 1.75rem;
  font-weight: 700;
  color: #0f172a;
  letter-spacing: -0.025em;
}

.budget-slider {
  width: 100%;
  margin-top: 0.5rem;
  accent-color: #2563eb;
  cursor: pointer;
}

.slider-range-labels {
  display: flex;
  justify-content: space-between;
  font-size: 0.75rem;
  color: #94a3b8;
  margin-top: 0.125rem;
}

/* ── Lead time controls ────────────────────────────────────────── */
.lead-time-group {
  flex: 0 0 auto;
  min-width: 220px;
}

.lead-time-options {
  display: flex;
  gap: 0.5rem;
  flex-wrap: nowrap;
}

.lead-time-btn {
  padding: 0.5rem 1.25rem;
  border: 1px solid #cbd5e1;
  border-radius: 20px;
  background: white;
  color: #64748b;
  font-size: 0.875rem;
  font-weight: 500;
  cursor: pointer;
  transition: all 0.2s ease;
  white-space: nowrap;
}

.lead-time-btn:hover {
  border-color: #93c5fd;
  color: #2563eb;
}

/* Active lead time button uses the same blue-tint as active nav tabs */
.lead-time-btn.active {
  background: #eff6ff;
  color: #2563eb;
  border-color: #bfdbfe;
  font-weight: 600;
}

/* ── Recommended items table footer ───────────────────────────── */
.empty-state {
  padding: 2rem;
  text-align: center;
  color: #64748b;
  font-size: 0.938rem;
}

.recommendation-footer {
  display: flex;
  justify-content: flex-end;
  gap: 2rem;
  padding: 0.75rem 0.75rem 0;
  margin-top: 0.5rem;
  border-top: 1px solid #e2e8f0;
  font-size: 0.875rem;
  color: #334155;
}

/* ── Place Order button ────────────────────────────────────────── */
.place-order-row {
  display: flex;
  justify-content: flex-end;
  padding-top: 1rem;
  margin-top: 0.5rem;
}

.place-order-btn {
  background: #2563eb;
  color: white;
  padding: 0.75rem 2rem;
  border: none;
  border-radius: 8px;
  font-size: 0.938rem;
  font-weight: 600;
  cursor: pointer;
  transition: background 0.2s ease, opacity 0.2s ease;
}

.place-order-btn:hover:not(:disabled) {
  background: #1d4ed8;
}

.place-order-btn:disabled {
  opacity: 0.5;
  cursor: not-allowed;
}
</style>
