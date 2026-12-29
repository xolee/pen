<script setup lang="ts">
import { ref, computed } from 'vue'

interface Row { price: string; qty: number | '' }
interface Target { id: number; name: string; buys: Row[]; sells: Row[] }
interface Stats {
  buyAmount: number; buyQty: number
  sellAmount: number; sellQty: number
  buyAvg: number; sellAvg: number
  diff: number; rate: number
}

const num = (v: unknown): number => {
  const n = Number(v)
  return Number.isNaN(n) ? 0 : n
}
const amt = (row: Row) => num(row.price) * num(row.qty)

const fmt = (n: number, d = 2) => {
  const v = Number(n)
  if (!Number.isFinite(v)) return (0).toFixed(d)
  return v.toLocaleString('zh-CN', {
    minimumFractionDigits: d, maximumFractionDigits: d,
  })
}
const fmtQty = (n: number) => {
  const v = Number(n)
  if (!Number.isFinite(v)) return '0'
  return Number(v.toFixed(4)).toLocaleString('zh-CN')
}
const fmtPrice = (v: unknown): string => {
  if (v === '' || v === null || v === undefined) return ''
  const n = Number(v)
  if (!Number.isFinite(n)) return ''
  return n.toFixed(3)
}
const fmtRate = (n: number) => {
  const v = Number(n)
  if (!Number.isFinite(v) || v === 0) return '0.00%'
  return (v > 0 ? '+' : '') + v.toFixed(2) + '%'
}

const calcStats = (t: Target): Stats => {
  const buyAmount  = t.buys.reduce((s, r) => s + amt(r), 0)
  const buyQty     = t.buys.reduce((s, r) => s + num(r.qty), 0)
  const sellAmount = t.sells.reduce((s, r) => s + amt(r), 0)
  const sellQty    = t.sells.reduce((s, r) => s + num(r.qty), 0)
  return {
    buyAmount, buyQty, sellAmount, sellQty,
    buyAvg:  buyQty  > 0 ? buyAmount  / buyQty  : 0,
    sellAvg: sellQty > 0 ? sellAmount / sellQty : 0,
    diff: sellAmount - buyAmount,
    rate: buyAmount > 0 ? ((sellAmount - buyAmount) / buyAmount) * 100 : 0,
  }
}

let uid = 1
const nextId = () => uid++

const targets = ref<Target[]>([{
  id: nextId(),
  name: '示例 ETF',
  buys:  [{ price: '', qty: '' }],
  sells: [{ price: '', qty: '' }],
}])

const statsMap = computed<Record<number, Stats>>(() => {
  const map: Record<number, Stats> = {}
  for (const t of targets.value) map[t.id] = calcStats(t)
  return map
})

const totals = computed(() => {
  let buyAmount = 0, buyQty = 0, sellAmount = 0, sellQty = 0
  for (const t of targets.value) {
    const s = calcStats(t)
    buyAmount += s.buyAmount; buyQty += s.buyQty
    sellAmount += s.sellAmount; sellQty += s.sellQty
  }
  const diff = sellAmount - buyAmount
  return {
    buyAmount, buyQty, sellAmount, sellQty, diff,
    rate: buyAmount > 0 ? (diff / buyAmount) * 100 : 0,
  }
})

const addTarget = () => targets.value.push({
  id: nextId(), name: '新标的',
  buys:  [{ price: '', qty: '' }],
  sells: [{ price: '', qty: '' }],
})
const removeTarget = (i: number) => targets.value.splice(i, 1)

const addRow = (list: Row[]) => list.push({ price: '', qty: '' })
const removeRow = (list: Row[], i: number) => {
  if (list.length > 1) list.splice(i, 1)
  else { list[0].price = ''; list[0].qty = '' }
}
</script>

<template>
  <div class="min-h-screen py-6 px-3 md:px-6">
    <div class="max-w-6xl mx-auto">
      <!-- 顶部 -->
      <div class="mb-5 flex flex-wrap items-end justify-between gap-3">
        <div>
          <h1 class="text-2xl font-bold text-gray-800">ETF 买卖盈亏计算器</h1>
          <p class="text-sm text-gray-500 mt-1">支持多个标的 · 多笔交易 · 实时计算</p>
        </div>
        <button
          @click="addTarget"
          class="px-4 py-2 bg-blue-600 text-white text-sm font-medium rounded-lg shadow-sm hover:bg-blue-700 focus:outline-none focus:ring-2 focus:ring-blue-400 transition"
        >+ 添加标的</button>
      </div>

      <!-- 全局汇总 -->
      <div class="bg-white rounded-xl shadow-sm border border-gray-200 mb-5 p-4">
        <div class="text-xs text-gray-400 font-medium mb-3">全部标的汇总</div>
        <div class="grid grid-cols-2 md:grid-cols-5 gap-4">
          <div>
            <div class="text-xs text-gray-500">买入总量</div>
            <div class="text-base font-semibold text-gray-800 tabular-nums">{{ fmtQty(totals.buyQty) }}</div>
          </div>
          <div>
            <div class="text-xs text-gray-500">买入总额</div>
            <div class="text-base font-semibold text-gray-800 tabular-nums">{{ fmt(totals.buyAmount) }}</div>
          </div>
          <div>
            <div class="text-xs text-gray-500">卖出总额</div>
            <div class="text-base font-semibold text-gray-800 tabular-nums">{{ fmt(totals.sellAmount) }}</div>
          </div>
          <div>
            <div class="text-xs text-gray-500">买卖差额</div>
            <div class="text-base font-bold tabular-nums" :class="totals.diff >= 0 ? 'text-red-600' : 'text-green-600'">
              {{ fmt(totals.diff) }}
            </div>
          </div>
          <div>
            <div class="text-xs text-gray-500">收益率</div>
            <div class="text-base font-bold tabular-nums" :class="totals.rate >= 0 ? 'text-red-600' : 'text-green-600'">
              {{ fmtRate(totals.rate) }}
            </div>
          </div>
        </div>
      </div>

      <!-- 空状态 -->
      <div v-if="targets.length === 0"
           class="bg-white rounded-xl shadow-sm border border-gray-200 p-10 text-center text-gray-400 text-sm">
        暂无标的，点击右上角「+ 添加标的」开始计算
      </div>

      <!-- 标的列表 -->
      <div v-for="(t, ti) in targets" :key="t.id"
           class="bg-white rounded-xl shadow-sm border border-gray-200 mb-5 overflow-hidden">
        <div class="flex items-center justify-between px-4 py-3 bg-gray-50 border-b border-gray-100">
          <div class="flex items-center gap-3 flex-1 min-w-0">
            <span class="text-xs text-gray-400 flex-shrink-0 tabular-nums">#{{ ti + 1 }}</span>
            <input v-model="t.name" placeholder="标的名称（如 沪深300ETF）"
              class="flex-1 min-w-0 border border-gray-200 bg-white hover:border-gray-300 focus:border-blue-400 focus:ring-2 focus:ring-blue-100 rounded-lg px-3 py-1.5 text-sm font-semibold text-gray-800 focus:outline-none transition" />
          </div>
          <button @click="removeTarget(ti)"
            class="ml-2 text-sm text-gray-400 hover:text-red-600 px-2 py-1 rounded hover:bg-red-50 transition flex-shrink-0">删除</button>
        </div>

        <div class="grid grid-cols-1 lg:grid-cols-2 gap-4 p-4">
          <!-- 买入区 -->
          <div class="p-4 bg-red-50 border border-red-100 rounded-lg">
            <div class="flex items-center justify-between mb-3">
              <div class="flex items-center gap-2">
                <span class="w-2 h-2 rounded-full bg-red-500"></span>
                <span class="text-sm font-semibold">买入</span>
                <span class="text-xs">共 {{ t.buys.length }} 笔</span>
              </div>
            </div>

            <div class="flex items-center gap-2 mb-1.5 px-1 text-xs">
              <div class="flex-1">买入单价</div>
              <div class="flex-1">买入数量</div>
              <div class="w-24 text-right">买入总价</div>
              <div class="w-7"></div>
            </div>

            <div v-for="(r, ri) in t.buys" :key="ri" class="flex items-center gap-2 mb-2">
              <div class="flex-1 relative">
                <input
                  v-model="r.price"
                  type="text"
                  inputmode="decimal"
                  @blur="r.price = fmtPrice(r.price)"
                  @keydown.enter.prevent="addRow(t.buys)"
                  class="w-full pl-2.5 pr-7 py-1.5 border border-red-200 rounded-lg text-sm text-right bg-white focus:outline-none focus:border-red-400 focus:ring-2 focus:ring-red-100 transition"
                  placeholder="0.000"
                />
                <span class="absolute right-2 top-1/2 -translate-y-1/2 text-xs pointer-events-none">元</span>
              </div>
              <div class="flex-1 relative">
                <input
                  v-model.number="r.qty"
                  type="number"
                  step="1"
                  min="0"
                  @keydown.enter.prevent="addRow(t.buys)"
                  class="w-full pl-2.5 pr-7 py-1.5 border border-red-200 rounded-lg text-sm text-right bg-white focus:outline-none focus:border-red-400 focus:ring-2 focus:ring-red-100 transition"
                  placeholder="0"
                />
                <span class="absolute right-2 top-1/2 -translate-y-1/2 text-xs pointer-events-none">份</span>
              </div>
              <div class="w-24 text-right text-sm font-semibold tabular-nums">
                {{ fmt(amt(r)) }}
              </div>
              <button
                @click="removeRow(t.buys, ri)"
                title="删除该行"
                class="w-7 h-7 flex items-center justify-center text-gray-500 hover:text-red-500 hover:bg-red-100 rounded-lg transition text-lg leading-none"
              >
                ×
              </button>
            </div>

            <button
              @click="addRow(t.buys)"
              class="mt-1 w-full py-1.5 border border-dashed border-red-300 text-red-600 text-sm rounded-lg hover:bg-red-100 hover:border-red-400 transition"
            >
              + 添加买入记录
            </button>
          </div>

          <!-- 卖出区 -->
          <div class="p-4 bg-blue-50 border border-blue-100 rounded-lg">
            <div class="flex items-center justify-between mb-3">
              <div class="flex items-center gap-2">
                <span class="w-2 h-2 rounded-full bg-blue-500"></span>
                <span class="text-sm font-semibold">卖出</span>
                <span class="text-xs">共 {{ t.sells.length }} 笔</span>
              </div>
            </div>

            <div class="flex items-center gap-2 mb-1.5 px-1 text-xs">
              <div class="flex-1">卖出单价</div>
              <div class="flex-1">卖出数量</div>
              <div class="w-24 text-right">卖出总价</div>
              <div class="w-7"></div>
            </div>

            <div v-for="(r, ri) in t.sells" :key="ri" class="flex items-center gap-2 mb-2">
              <div class="flex-1 relative">
                <input
                  v-model="r.price"
                  type="text"
                  inputmode="decimal"
                  @blur="r.price = fmtPrice(r.price)"
                  @keydown.enter.prevent="addRow(t.sells)"
                  class="w-full pl-2.5 pr-7 py-1.5 border border-blue-200 rounded-lg text-sm text-right bg-white focus:outline-none focus:border-blue-400 focus:ring-2 focus:ring-blue-100 transition"
                  placeholder="0.000"
                />
                <span class="absolute right-2 top-1/2 -translate-y-1/2 text-xs pointer-events-none">元</span>
              </div>
              <div class="flex-1 relative">
                <input
                  v-model.number="r.qty"
                  type="number"
                  step="1"
                  min="0"
                  @keydown.enter.prevent="addRow(t.sells)"
                  class="w-full pl-2.5 pr-7 py-1.5 border border-blue-200 rounded-lg text-sm text-right bg-white focus:outline-none focus:border-blue-400 focus:ring-2 focus:ring-blue-100 transition"
                  placeholder="0"
                />
                <span class="absolute right-2 top-1/2 -translate-y-1/2 text-xs pointer-events-none">份</span>
              </div>
              <div class="w-24 text-right text-sm font-semibold tabular-nums">
                {{ fmt(amt(r)) }}
              </div>
              <button
                @click="removeRow(t.sells, ri)"
                title="删除该行"
                class="w-7 h-7 flex items-center justify-center text-gray-500 hover:text-blue-500 hover:bg-blue-100 rounded-lg transition text-lg leading-none"
              >
                ×
              </button>
            </div>

            <button
              @click="addRow(t.sells)"
              class="mt-1 w-full py-1.5 border border-dashed border-blue-300 text-blue-600 text-sm rounded-lg hover:bg-blue-100 hover:border-blue-400 transition"
            >
              + 添加卖出记录
            </button>
          </div>
        </div>

        <!-- 该标的汇总 -->
        <div class="border-t border-gray-100 bg-gray-50 px-4 py-3">
          <div class="grid grid-cols-2 md:grid-cols-3 lg:grid-cols-6 gap-3">
            <div>
              <div class="text-xs text-gray-500">买入均价</div>
              <div class="text-sm font-semibold tabular-nums">{{ fmtPrice(statsMap[t.id].buyAvg) }}</div>
            </div>
            <div>
              <div class="text-xs text-gray-500">买入总量</div>
              <div class="text-sm font-semibold tabular-nums">{{ fmtQty(statsMap[t.id].buyQty) }}</div>
            </div>
            <div>
              <div class="text-xs text-gray-500">买入总额</div>
              <div class="text-sm font-semibold tabular-nums">{{ fmt(statsMap[t.id].buyAmount) }}</div>
            </div>
            <div>
              <div class="text-xs text-gray-500">卖出均价</div>
              <div class="text-sm font-semibold tabular-nums">{{ fmtPrice(statsMap[t.id].sellAvg) }}</div>
            </div>
            <div>
              <div class="text-xs text-gray-500">卖出总量</div>
              <div class="text-sm font-semibold tabular-nums">{{ fmtQty(statsMap[t.id].sellQty) }}</div>
            </div>
            <div>
              <div class="text-xs text-gray-500">卖出总额</div>
              <div class="text-sm font-semibold tabular-nums">{{ fmt(statsMap[t.id].sellAmount) }}</div>
            </div>
          </div>

          <div class="mt-3 pt-3 border-t border-gray-200 flex flex-wrap items-center justify-between gap-4">
            <div class="flex items-baseline gap-2">
              <span class="text-sm text-gray-500">买卖差额</span>
              <span class="text-xl font-bold tabular-nums" :class="statsMap[t.id].diff >= 0 ? 'text-red-600' : 'text-green-600'">
                {{ fmt(statsMap[t.id].diff) }}
              </span>
            </div>
            <div class="flex items-baseline gap-2">
              <span class="text-sm text-gray-500">收益率</span>
              <span class="text-xl font-bold tabular-nums" :class="statsMap[t.id].rate >= 0 ? 'text-red-600' : 'text-green-600'">
                {{ fmtRate(statsMap[t.id].rate) }}
              </span>
            </div>
          </div>

          <div
            v-if="statsMap[t.id].buyQty !== statsMap[t.id].sellQty && (statsMap[t.id].buyQty > 0 || statsMap[t.id].sellQty > 0)"
            class="mt-3 text-xs text-yellow-700 bg-yellow-50 border border-yellow-200 rounded-lg px-3 py-1.5"
          >
            提示：买入数量（{{ fmtQty(statsMap[t.id].buyQty) }}）与卖出数量（{{ fmtQty(statsMap[t.id].sellQty) }}）不一致，差额中包含未平仓部分，结果仅供参考。
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<style scoped>
input[type='number']::-webkit-outer-spin-button,
input[type='number']::-webkit-inner-spin-button {
  -webkit-appearance: none;
  margin: 0;
}
input[type='number'] {
  -moz-appearance: textfield;
}
</style>