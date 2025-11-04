<script setup>
import { ref, watch, onMounted, onBeforeUnmount } from 'vue'
import * as d3 from 'd3'

const props = defineProps({
  width: { type: Number, default: 600 },
  height: { type: Number, default: 600 },
  nodes: { type: Array, default: () => [] }, // [{ id, group }]
  links: { type: Array, default: () => [] }, // [{ source, target }]
  background: { type: String, default: '#ffffff' }
})

const svgRef = ref(null)
let simulation
let resizeObserver

// Generate sample network data if none provided
const generateSampleData = () => {
  const sampleNodes = []
  const sampleLinks = []
  const numNodes = 150
  const numClusters = 3
  
  // Create nodes with cluster assignments
  for (let i = 0; i < numNodes; i++) {
    sampleNodes.push({
      id: i,
      group: Math.floor(Math.random() * numClusters)
    })
  }
  
  // Create links with higher probability within clusters
  for (let i = 0; i < numNodes; i++) {
    const numLinks = Math.floor(Math.random() * 5) + 2
    for (let j = 0; j < numLinks; j++) {
      const target = Math.floor(Math.random() * numNodes)
      if (target !== i) {
        sampleLinks.push({ source: i, target })
      }
    }
  }
  
  return { nodes: sampleNodes, links: sampleLinks }
}

const draw = () => {
  const svg = d3.select(svgRef.value)
  if (!svg.node()) return

  // Clear existing content
  svg.selectAll('*').remove()

  // Use provided data or generate sample
  let nodeData = props.nodes.length > 0 ? props.nodes : null
  let linkData = props.links.length > 0 ? props.links : null
  
  if (!nodeData || !linkData) {
    const sampleData = generateSampleData()
    nodeData = sampleData.nodes
    linkData = sampleData.links
  }

  // Create copies to avoid mutating props
  const nodes = nodeData.map(d => ({ ...d }))
  const links = linkData.map(d => ({ ...d }))

  // Color scale for different groups/clusters
  const colorScale = d3.scaleOrdinal()
    .domain([0, 1, 2])
    .range(['#ef4444', '#3b82f6', '#6b7280']) // red, blue, gray

  // Create force simulation
  simulation = d3.forceSimulation(nodes)
    .force('link', d3.forceLink(links).id(d => d.id).distance(30))
    .force('charge', d3.forceManyBody().strength(-50))
    .force('center', d3.forceCenter(props.width / 2, props.height / 2))
    .force('collision', d3.forceCollide().radius(8))

  // Create link elements
  const link = svg.append('g')
    .attr('class', 'links')
    .selectAll('line')
    .data(links)
    .join('line')
    .attr('stroke', '#999')
    .attr('stroke-opacity', 0.3)
    .attr('stroke-width', 1)

  // Create node elements
  const node = svg.append('g')
    .attr('class', 'nodes')
    .selectAll('circle')
    .data(nodes)
    .join('circle')
    .attr('r', d => {
      // Vary node size slightly
      const baseSize = 5
      return baseSize + Math.random() * 2
    })
    .attr('fill', d => colorScale(d.group || 0))
    .attr('stroke', '#fff')
    .attr('stroke-width', 1.5)
    .call(drag(simulation))

  // Add hover effects
  node
    .on('mouseenter', function() {
      d3.select(this)
        .transition()
        .duration(200)
        .attr('r', function() {
          return +d3.select(this).attr('r') * 1.5
        })
    })
    .on('mouseleave', function() {
      d3.select(this)
        .transition()
        .duration(200)
        .attr('r', function() {
          return +d3.select(this).attr('r') / 1.5
        })
    })

  // Update positions on each tick
  simulation.on('tick', () => {
    link
      .attr('x1', d => d.source.x)
      .attr('y1', d => d.source.y)
      .attr('x2', d => d.target.x)
      .attr('y2', d => d.target.y)

    node
      .attr('cx', d => d.x)
      .attr('cy', d => d.y)
  })
}

// Drag behavior
const drag = (simulation) => {
  function dragstarted(event) {
    if (!event.active) simulation.alphaTarget(0.3).restart()
    event.subject.fx = event.subject.x
    event.subject.fy = event.subject.y
  }
  
  function dragged(event) {
    event.subject.fx = event.x
    event.subject.fy = event.y
  }
  
  function dragended(event) {
    if (!event.active) simulation.alphaTarget(0)
    event.subject.fx = null
    event.subject.fy = null
  }
  
  return d3.drag()
    .on('start', dragstarted)
    .on('drag', dragged)
    .on('end', dragended)
}

watch(() => [props.width, props.height, props.nodes, props.links], () => {
  if (simulation) simulation.stop()
  draw()
}, { deep: true })

onMounted(() => {
  draw()
  
  if (window && 'ResizeObserver' in window) {
    resizeObserver = new ResizeObserver(() => {
      if (simulation) simulation.stop()
      draw()
    })
    if (svgRef.value?.parentElement) {
      resizeObserver.observe(svgRef.value.parentElement)
    }
  }
})

onBeforeUnmount(() => {
  if (simulation) simulation.stop()
  if (resizeObserver && svgRef.value?.parentElement) {
    resizeObserver.unobserve(svgRef.value.parentElement)
    resizeObserver = undefined
  }
})
</script>

<template>
  <div class="graph-wrap" role="img" aria-label="Network graph visualization">
    <svg
      ref="svgRef"
      :width="width"
      :height="height"
      :style="{ background }"
      xmlns="http://www.w3.org/2000/svg"
    />
  </div>
</template>

<style scoped>
.graph-wrap {
  display: inline-block;
  line-height: 0;
  border-radius: 8px;
  overflow: hidden;
  box-shadow: 0 1px 2px rgba(0,0,0,0.06), 0 1px 3px rgba(0,0,0,0.1);
}

.graph-wrap svg {
  display: block;
}
</style>
