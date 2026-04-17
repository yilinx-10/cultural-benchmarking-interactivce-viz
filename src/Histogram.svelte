<script>
    import * as d3 from 'd3';
    import { onMount } from 'svelte';

    export let data;
    export let fullData;
    export let variable;
    export let filter;
    export let update;
    export let title = '';
    export let selectedCountries = new Set();

    let margin = {top: 10, right: 30, bottom: 30, left: 40};
    let width = 360;
    let height = 200;
    let chartW = width - margin.left - margin.right;
    let chartH = height - margin.top - margin.bottom;

    let brushLayer;
    let xAxis;
    let yAxis;

    $: xScale = d3.scaleLinear()
        .range([0, chartW])
        .domain(d3.extent(fullData.map(d => d.properties[variable])));

    $: binData = d3.histogram()
        .value(d => d.properties[variable])
        .domain(xScale.domain())
        .thresholds(xScale.ticks(30));

    $: backgroundBins = binData(fullData);
    $: bins = binData(data);

    $: yScale = d3.scaleLinear()
        .range([chartH, 0])
        .domain([0, d3.max(backgroundBins, d => d.length)]);

    // axes update reactively, but brush is set up only once
    $: if (xAxis) d3.select(xAxis).call(d3.axisBottom(xScale));
    $: if (yAxis) d3.select(yAxis).call(d3.axisLeft(yScale));

    $: selectedValues = fullData
    .filter(d => selectedCountries.has(d.properties.country))
    .map(d => +d.properties[variable])
    .filter(v => !isNaN(v));

    onMount(() => {
        const brush = d3.brushX()
            .extent([[0, 0], [chartW, chartH]])
            .on("brush", (event) => {
                if (event.selection) {
                    update([
                        xScale.invert(event.selection[0]),  // xScale is a module-level reactive var, still fresh
                        xScale.invert(event.selection[1])
                    ]);
                }
            })
            .on("end", (event) => {
                if (!event.selection) update([]);
            });

        d3.select(brushLayer).call(brush);
    });
</script>

<main>
  {#if title}
    <div style="text-align:center; font-size:12px; font-weight:bold; margin-bottom:4px">
      {title}
    </div>
  {/if}
    <svg {width} {height}>
        <g transform="translate({margin.left}, {margin.top})">
            {#each backgroundBins as d}
                <rect class = "backgroundbar"
                    x={xScale(d.x0)} 
                    y={yScale(d.length)}
                    width={xScale(d.x1) - xScale(d.x0)}
                    height={chartH - yScale(d.length)}/>
            {/each}
            {#each bins as d}
                <rect class = "bar"
                    x={xScale(d.x0)} 
                    y={yScale(d.length)}
                    width={xScale(d.x1) - xScale(d.x0)}
                    height={chartH - yScale(d.length)}/>
            {/each}
        </g>

        <g transform="translate({margin.left}, {margin.top})"
            bind:this={brushLayer} />
       
        <g transform="translate({margin.left}, {chartH + margin.top})" 
            bind:this={xAxis} />

        <g transform="translate({margin.left}, {margin.top})"
            bind:this={yAxis} />
        
        {#each selectedValues as v}
        <line
            x1={xScale(v)} x2={xScale(v)}
            y1={0} y2={height}
            stroke="orange"
            stroke-width="1"
            stroke-dasharray="4"
            opacity="0.8"
        />
        {/each}
      </svg>
</main>

<style>
    .bar {
        fill: goldenrod;
        stroke: white;
        stroke-width: 1px;
    }

    .backgroundbar {
        fill: grey;
    }
 </style>