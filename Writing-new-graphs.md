# Writing new graphs
The statistical graphs in the dashboard are written using the ApexCharts.js library. [documentation](https://apexcharts.com/docs/)

## Make a new component

To write a new type of graph the easiest way is to create an new component with the following template:
To customize edit the chartOptions following the apexcharts documentation

```javascript
//ExampleChart.vue
<template>
    <apexchart :options="chartOptions" :series="chartSeries"></apexchart>
</template>

<script>
export default {
  name: 'example-chart',
  data () {
    return {
        chartOptions: {
            chart: {
                type: 'line'
                width: '100%',
                height: '100%',
                toolbar: {
                   show: false
                },
             },
            title: {
                text: 'Example Graph'
            }
            xaxis: {
                title: {
                    text: 'Example xaxis title'
                }
            },
            yaxis: {
                title: {
                    text: 'Example yaxis title'
                }
            }
        },

        chartSeries: {
           name: 'Example Series',
           data: [1,2,3,4,5,6,7,8,9,10]
        }
    }
  },
}
</script>
```

and finally add to one of the two graph locations(Here TimingStatistics):
```javascript
//TimingStatistics.vue
<template>
... // Add a new navigation item called Example Chart
<b-nav tabs align="center" class="w-100">
                <b-nav-item :active="selected === 'runtimes'" @click="selected = 'runtimes'">Median runtimes</b-nav-item>
                <b-nav-item :active="selected === 'timing'" @click="selected = 'timing'">Timeline</b-nav-item>
                <b-nav-item :active="selected === 'overall'" @click="selected = 'overall'">Recent Statistics</b-nav-item>
                <b-nav-item :active="selected === 'example" @click="selected = 'example'">ExampleGraph></b-nav-item> // Here
            </b-nav>
...

... // and add the chart to the template
<b-col v-show="selected === 'example'" class=" h-100 pb-1 chart">
    <example-chart></example-chart>
</b-col>
...
</template>
<script>
import ExampleGraph from '@/components/ExampleChart.vue' // and add a import

```


