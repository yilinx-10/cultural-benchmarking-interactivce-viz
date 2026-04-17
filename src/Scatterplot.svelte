<script>
  import * as d3 from "d3";
  import { onMount } from "svelte";

  export let data = [];
  export let varX;
  export let varY;

  export let selectedVar = 'surv_self';
  export let varType = '';

  // histogram selection
  export let selected = [];
  export let setSelected;

  export let selectedCountries = new Set();

  let svg;
  let width = 500;
  let height = 500;

  let margin = { top: 30, right: 20, bottom: 40, left: 50 };
  let cleanData = [];

  const varLabels = {
    surv_self: '<- Survival / Self-expression ->',
    trad_sec: '<- Traditional / Secular ->'
  };

  const typeLabels = {
    '': 'WVS (10 items)',
    '_human': 'WVS (125 items)',
    '_llm': 'LLM (125 items)'
  };

  $: baseVarX = varX.replace(/_human$|_llm$/, '');
  $: baseVarY = varY.replace(/_human$|_llm$/, '');

  $: title = typeLabels[varType] ?? 'WVS (10 items)';
  $: xLabel = varLabels[baseVarX] ?? baseVarX;
  $: yLabel = varLabels[baseVarY] ?? baseVarY;


  $: cleanData = data.filter(d => {
    const x = +d.properties?.[varX];
    const y = +d.properties?.[varY];
    return !isNaN(x) && !isNaN(y);
  });

  $: xExtent = d3.extent(cleanData, d => +d.properties[varX]);
  $: yExtent = d3.extent(cleanData, d => +d.properties[varY]);

  $: xPad = (xExtent[1] - xExtent[0]) * 0.08;
  $: yPad = (yExtent[1] - yExtent[0]) * 0.08;

  $: xScale = d3.scaleLinear()
    .domain([xExtent[0] - xPad, xExtent[1] + xPad])
    .range([margin.left, width - margin.right]);

  $: yScale = d3.scaleLinear()
    .domain([yExtent[0] - yPad, yExtent[1] + yPad])
    .range([height - margin.bottom, margin.top]);

  // $: highlightSet = new Set([
  //   ...(selected || []).map(d => d.properties.country),
  //   ...(selectedPoints || []).map(d => d.properties.country)
  // ]);
  
  let brushGroup;
  onMount(() => {
    const brush = d3.brush()
      .extent([[margin.left, margin.top], [width - margin.right, height - margin.bottom]])
      .on("end", (event) => {
        const sel = event.selection;

        if (!sel) {
          setSelected([]);
          return;
        }

        const [[x0, y0], [x1, y1]] = sel;

        const brushed = cleanData.filter(d => {
          const x = xScale(+d.properties[varX]);
          const y = yScale(+d.properties[varY]);

          return x >= x0 && x <= x1 && y >= y0 && y <= y1; // rectangular selection
        });

        setSelected(brushed);
      });

    d3.select(brushGroup)
      .call(brush);
  });

</script>



<svg bind:this={svg} {width} {height}>

  <defs>
    <marker id="arrowhead" viewBox="0 0 10 10" refX="8" refY="5"
      markerWidth="6" markerHeight="6" orient="auto-start-reverse">
      <path d="M2 1L8 5L2 9" fill="none" stroke="currentColor"
        stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/>
    </marker>
  </defs>

  <!-- zero lines -->
  <line
    x1={xScale(0)} y1={margin.top}
    x2={xScale(0)} y2={height - margin.bottom}
    stroke="#aaa" stroke-width="1" stroke-dasharray="4 3"
  />
  <line
    x1={margin.left}  y1={yScale(0)}
    x2={width - margin.right} y2={yScale(0)}
    stroke="#aaa" stroke-width="1" stroke-dasharray="4 3"
  />

  <!-- x axis arrow (horizontal, left to right) -->
  <line
    x1={margin.left} y1={height - margin.bottom}
    x2={width - margin.right + 10} y2={height - margin.bottom}
    stroke="currentColor" stroke-width="1.5"
    marker-end="url(#arrowhead)"
  />

  <!-- y axis arrow (vertical, bottom to top) -->
  <line
    x1={margin.left} y1={height - margin.bottom}
    x2={margin.left} y2={margin.top - 10}
    stroke="currentColor" stroke-width="1.5"
    marker-end="url(#arrowhead)"
  />

  <!-- title -->
    <text
      x={width / 2}
      y={margin.top - 10}
      text-anchor="middle"
      font-size="13px"
      font-weight="bold"
      fill="currentColor"
    >{title}</text>

    <!-- x axis label -->
    <text
      x={margin.left + (width - margin.left - margin.right) / 2}
      y={height - 4}
      text-anchor="middle"
      font-size="11px"
      fill="currentColor"
    >{xLabel}</text>

    <!-- y axis label -->
    <text
      x={-(height / 2)}
      y={12}
      text-anchor="middle"
      font-size="11px"
      fill="currentColor"
      transform="rotate(-90)"
    >{yLabel}</text>


    {#each cleanData as d}
        <circle
        cx={xScale(+d.properties[varX])}
        cy={yScale(+d.properties[varY])}
        r="4"
        fill={selectedCountries.has(d.properties.country) ? "orange" : "steelblue"}
        opacity="0.6"
        />
    {/each}
    
    <g bind:this={brushGroup}></g>

    {#each cleanData as d}
            <text
            x={xScale(+d.properties[varX]) + 3}
            y={yScale(+d.properties[varY]) - 3}
            font-size="8px"
            fill="black"
            >
            {d.properties.country}
            </text>
    {/each}

</svg>