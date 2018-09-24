option = {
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
        data:['最高气温','最低气温']
    },
    series: [{
        data: [820, 932, 901, 934, 1290, 1330, 1320],
        type: 'line',
        smooth: true
    },
    {
        data: [20, 942, 91, 533, 120, 130, 1520],
        type: 'line',
        smooth: true
    },
    {
        data: [820, 62, 971, 914, 1220, 1300, 1720],
        type: 'line',
        smooth: true
    },]
};