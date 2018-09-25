function initChart() {
    try {
        var _optionEchart = {
            xAxis: { 
                type: 'category', 
                data: ['Mon', 'Tue', 'Wed', 'Thu', 'Fri', 'Sat', 'Sun']
            },
            yAxis: { 
                type: 'value' 
            }, 
            tooltip: { 
                trigger: 'axis' 
            }, 
            legend: { 
                data:[
                'Vương Hữu Tri',
                'Võ Việt Hà',
                'Lê Quang Vũ'
                ] 
            }, 
            series: [
            { 
                data: [820, 932, 901, 934, 1290, 1330, 1320], type: 'line',smooth: true, name: 'Vương Hữu Tri'
            }, 
            { 
                data: [20, 942, 91, 533, 120, 130, 1520], type: 'line', smooth: true, name: 'Võ Việt Hà'
            }, 
            { 
                data: [820, 62, 971, 914, 1220, 1300, 1720], type: 'line', smooth: true, name: 'Lê Quang Vũ'
            }
            ] 
        };
        var myChart = echarts.init(document.getElementById('progress_chart'));
        myChart.setOption(_optionEchart);
    } catch (e) {
        console.log('initChart : ' + e.message);
    }
} 