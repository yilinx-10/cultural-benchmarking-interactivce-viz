<script>
  import * as d3 from 'd3';
	import {onMount} from 'svelte';
  import Map from './Map.svelte';
  import Histogram from './Histogram.svelte';
  import Scatterplot from './Scatterplot.svelte';


	let data = [];
  let fullData = [];
  let filter1 = [];
  let filter2 = [];
  let filter3 = [];
  let selectedPoints = [];
  

  let var1 = 'surv_self';
  let var2 = 'trad_sec';
  let varType = '';

  let selectionFromClick = false;

  const varConfig = {
    surv_self: {
      color: d3.interpolateGreens,
      domain: [-2, 3]
    },
    trad_sec: {
      color: d3.interpolatePurples,
      domain: [-2, 3]
    }
  };

  let selectedVar = 'surv_self';
  $: activeVar = selectedVar + varType;

  function updateSelection(points) {
    selectedPoints = points;
  }

	onMount(async function() {
    // load data from csv 
    let surveyTable = d3.csv('survey.csv');
    let humanTable  = d3.csv('human.csv');
    let llmTable    = d3.csv('llm.csv');

    let geocoord = d3.json('test.geojson')
      .then((d) => d.features);

    let countryInfo = d3.csv('country_info.csv');

    await Promise.all([surveyTable,  humanTable, llmTable, countryInfo, geocoord]).then((values) => {
      // console.log(values);
      let survey = values[0];
      let human  = values[1];
      let llm    = values[2];
      let inf    = values[3];
      let geo    = values[4];

      console.log("geo total:", geo.length);

      console.log(
        "geo missing in country_info:",
        geo.filter(d => !inf.find(x => x.iso3 == d.properties.iso_a3)).length
      );

      console.log(
        inf
          .filter(x => !geo.find(d => d.properties.iso_a3 == x.iso3))
          .map(d => ({
            iso: d.iso3,
            country: d.country_mapped
          }))
      );

      let built = [];

      for (let i = 0; i < geo.length; i++) {
        let iso = geo[i].properties.iso_a3;

        // ----------------------------
        // find countryInf by ISO (for metadata)
        // ----------------------------
        let infMatch = null;
        let k = 0;

        while (!infMatch && k < inf.length) {
          if (inf[k].iso3 == iso) {
            infMatch = inf[k];
          } else {
            k++;
          }
        }

        geo[i].properties.country =
          infMatch ? infMatch.country_mapped : null;

        geo[i].properties.region =
          infMatch ? infMatch.region : null;

        geo[i].properties.continent =
          infMatch ? infMatch.continent : null;

        geo[i].properties.dev_status =
          infMatch ? infMatch.development_status : null;

        let surveyMatch = null;
        let j = 0;

        while (!surveyMatch && j < survey.length) {
          if (survey[j].Country == geo[i].properties.country) {
            surveyMatch = survey[j];
          } else {
            j++;
          }
        }

        if (surveyMatch) {
          geo[i].properties['surv_self'] = +surveyMatch['SurvSAgg'];
          geo[i].properties['trad_sec']  = +surveyMatch['TradAgg'];
        }

        // ----------------------------
        // HUMAN JOIN
        // ----------------------------
        let humanMatch = null;
        j = 0;

        while (!humanMatch && j < human.length) {
          if (human[j].Country == geo[i].properties.country) {
            humanMatch = human[j];
          } else {
            j++;
          }
        }

        if (humanMatch) {
          geo[i].properties['surv_self_human'] = +humanMatch['SurvSAgg'];
          geo[i].properties['trad_sec_human']  = +humanMatch['TradAgg'];
        }

        // ----------------------------
        // LLM JOIN
        // ----------------------------
        let llmMatch = null;
        j = 0;

        while (!llmMatch && j < llm.length) {
          if (llm[j].Country == geo[i].properties.country) {
            llmMatch = llm[j];
          } else {
            j++;
          }
        }

        if (llmMatch) {
          geo[i].properties['surv_self_llm'] = +llmMatch['SurvSAgg'];
          geo[i].properties['trad_sec_llm']  = +llmMatch['TradAgg'];
        }

        built.push(geo[i]);
      }
      data = built;     
      fullData = [...built];
    });
	});

  let selectedCountries = new Set(); // stores country name strings

  function handleMapClick(country) {
    selectionFromClick = true;
    if (!country) return;
    // toggle: click again to deselect
    if (selectedCountries.has(country)) {
      selectedCountries.delete(country);
    } else {
      selectedCountries.add(country);
    }
    selectedCountries = new Set(selectedCountries); // reassign to trigger reactivity
  }

  function handleBrushSelect(points) {
    selectionFromClick = true;
    // replace selection with brushed countries
    selectedCountries = new Set(points.map(d => d.properties.country));
  }

  function updateData() {
    selectionFromClick = false;
    let filtered = fullData.filter(d => {
      const v1ok = filter1.length === 0 ||
        (d.properties[selectedVar] >= filter1[0] && d.properties[selectedVar] <= filter1[1]);
      const v2ok = filter2.length === 0 ||
        (d.properties[selectedVar + '_human'] >= filter2[0] && d.properties[selectedVar + '_human'] <= filter2[1]);
      const v3ok = filter3.length === 0 ||
        (d.properties[selectedVar + '_llm'] >= filter3[0] && d.properties[selectedVar + '_llm'] <= filter3[1]);
      return v1ok && v2ok && v3ok;
    });
    console.log("filtered", filtered.length, filter1, filter2, filter3);

    data = [...filtered];

    if (filter1.length > 0 || filter2.length > 0 || filter3.length > 0) {
      selectedCountries = new Set(
        filtered.filter(d => d.properties.country).map(d => d.properties.country)
      );
    } else {
      selectedCountries = new Set();
    }
  }
  $: {
    selectedVar;
    filter1 = [];
    filter2 = [];
    filter3 = [];
    data = [...fullData];
    selectedCountries = new Set();
  }
</script>

<main>
  <h2>Cultural Benchmarking - Representation Deviation by GPT5 </h2>
  <h3>Based on World Value Survey Wave 7 with 66 Participating Countries</h3>
  <div class="layout">

    <div class="row-top">
      <div class="col-map">
        <div class="controls">
          <select bind:value={selectedVar}>
            <option value="surv_self">Survival / Self-expression</option>
            <option value="trad_sec">Traditional / Secular</option>
          </select>
          <select bind:value={varType}>
            <option value="">WVS (10 items)</option>
            <option value="_human">WVS (125 items)</option>
            <option value="_llm">LLM (125 items)</option>
          </select>
        </div>
        <div class="map">
          <Map
            data={data}
            fullData={fullData}
            selectedVar={activeVar}
            varConfig={varConfig}
            selectedCountries={selectedCountries}
            onCountryClick={handleMapClick}
          />
        </div>
      </div>

      <div class="scatter">
        <Scatterplot
          data={data}
          varX={var1 + varType}
          varY={var2 + varType}
          selectedCountries={selectedCountries}
          setSelected={handleBrushSelect}
          selectedVar={selectedVar}
          varType={varType}
        />
      </div>
    </div>

    {#if selectedCountries.size > 0}
      <div class="selected-list">
        <strong>Selected countries:</strong>
        {[...selectedCountries].join(', ')}
      </div>
    {/if}

    <div class="row-bottom">
      <div class="hist">
        <Histogram data={data} fullData={fullData} variable={selectedVar} bind:filter={filter1} update={(f) => { filter1 = f; updateData(); }} title="WVS (10 items)" selectedCountries={selectionFromClick ? selectedCountries : new Set()} />
      </div>
      <div class="hist">
        <Histogram data={data} fullData={fullData} variable={selectedVar + '_human'} bind:filter={filter2} update={(f) => { filter2 = f; updateData(); }} title="WVS (125 items)" selectedCountries={selectionFromClick ? selectedCountries : new Set()} />
      </div>
      <div class="hist">
        <Histogram data={data} fullData={fullData} variable={selectedVar + '_llm'} bind:filter={filter3} update={(f) => { filter3 = f; updateData(); }} title="LLM (125 items)" selectedCountries={selectionFromClick ? selectedCountries : new Set()} />
      </div>
    </div>

  </div>
</main>

<style>
  .layout {
    display: flex;
    flex-direction: column;
    height: 100%;
    padding: 15px;
    gap: 5px;
    user-select: none;
  }

  .row-top {
    display: flex;
    flex-direction: row;
    flex: 2 1 0;
    gap: 5px;
    min-width: 0;
    margin-left: -150px;
  }

  .row-bottom {
    display: flex;
    flex-direction: row;
    flex: 1 1 0;
    gap: 5px;
    min-width: 0;
  }

  .col-map {
    display: flex;
    flex-direction: column;
    flex: 2 1 0;
    min-width: 0;
    gap: 5px;
  }

  .controls {
    flex: 0 0 auto;
    padding: 8px;
  }

  .map {
    flex: 1 1 0;
    min-width: 0;
    padding: 8px;
  }

  .scatter {
    flex: 1 1 0;
    min-width: 0;
    padding: 8px;
  }

  .hist {
    flex: 1 1 0;
    min-width: 0;
    padding: 8px;
  }
  .selected-list {
    padding: 6px 12px;
    font-size: 0.85rem;
    color: #333;
  }
</style>