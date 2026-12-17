<script setup lang="ts">
import { computed, ref } from 'vue'

type Point = [number, number]
type Polygon = Point[]
type Zone = Polygon[]

const props = defineProps<{ zones: Zone[] }>()
const selected_zone = ref(1)
const zone_names = ['First', 'Second', 'Third', 'Fourth']
const zone_colours = ['#5c99c6', '#e4ad55', '#71aa8b', '#ad85bd']
const view_centre = { x: 220, y: 142 }
const scale = 100
const reciprocal_points = [-1, 0, 1].flatMap(x =>
  [-1, 0, 1].map(y => [x, y] as Point),
)

const zone_polygons = computed(() => props.zones[selected_zone.value - 1])
const zone_colour = computed(() => zone_colours[selected_zone.value - 1])

function to_svg([x, y]: Point) {
  return { x: view_centre.x + x * scale, y: view_centre.y - y * scale }
}

function polygon_path(polygon: Polygon) {
  return polygon.map((point, index) => {
    const mapped = to_svg(point)
    return `${index ? 'L' : 'M'}${mapped.x},${mapped.y}`
  }).join(' ') + ' Z'
}
</script>

<template>
  <div class="brillouin-demo">
    <h2 class="zone-title">{{ zone_names[selected_zone - 1] }} Brillouin zone</h2>

    <svg
      viewBox="0 0 440 300"
      role="img"
      :aria-label="`${zone_names[selected_zone - 1]} Brillouin zone of a two-dimensional square lattice`"
    >
      <g class="axes">
        <path d="M70 142 H370 M220 20 V264" />
      </g>

      <path
        v-for="(polygon, index) in zone_polygons"
        :key="index"
        :d="polygon_path(polygon)"
        :fill="zone_colour"
        class="zone-region"
      />

      <g class="lattice-points">
        <circle
          v-for="(point, index) in reciprocal_points"
          :key="index"
          :cx="to_svg(point).x"
          :cy="to_svg(point).y"
          :r="point[0] === 0 && point[1] === 0 ? 4.2 : 3"
        />
      </g>

      <text x="378" y="147" class="axis-label">qₓ</text>
      <text x="226" y="17" class="axis-label">qᵧ</text>
      <text x="226" y="158" class="origin-label">Γ</text>
    </svg>

    <div class="zone-controls">
      <input
        v-model.number="selected_zone"
        type="range"
        min="1"
        max="4"
        step="1"
        aria-label="Brillouin zone order"
      />
      <div class="zone-labels" aria-hidden="true">
        <span>1st</span><span>2nd</span><span>3rd</span><span>4th</span>
      </div>
    </div>
  </div>
</template>

<style scoped>
.brillouin-demo {
  width: 100%;
  max-width: 590px;
  margin: 0 auto;
}

.zone-title {
  margin: 0 0 0.2rem;
  text-align: center;
  font-size: 1.1rem;
  font-weight: 600;
}

svg {
  display: block;
  width: 75%;
  margin: 0 auto;
  overflow: visible;
}

.axes {
  fill: none;
  stroke: currentColor;
  stroke-width: 1.2;
  opacity: 0.32;
}

.zone-region {
  fill-opacity: 0.62;
  stroke: #263746;
  stroke-width: 1.8;
  stroke-linejoin: round;
}

.lattice-points circle {
  fill: #354451;
  stroke: white;
  stroke-width: 0.8;
}

.axis-label,
.origin-label,
.unit-label {
  fill: currentColor;
  font-family: inherit;
}

.axis-label {
  font-size: 13px;
}

.origin-label {
  font-size: 12px;
  font-weight: 700;
}

.zone-controls {
  max-width: 500px;
  margin: -6px auto 0;
}

input[type='range'] {
  width: 100%;
  accent-color: #3c779e;
}

.zone-labels {
  display: flex;
  justify-content: space-between;
  padding: 0 2px;
  font-size: 12px;
  opacity: 0.72;
}
</style>
