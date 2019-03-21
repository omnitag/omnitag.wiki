:toc:
:toc-placement!:
toc::[]

= Send View Beacon With Content Group xxx

* Live demo: https://jsfiddle.net/sx8fjLyb/
* Content Group: https://developers.google.com/analytics/devguides/collection/protocol/v1/parameters#cg_

```html
<script>
 window.i13nData = {
    tagId: 'test',
    tag: {
      gtag: {
        enabled: true,
        downstreams: ['mp']
      },
    },
    i13nPage: {
      p: 'home' 
    }
};
</script>
<script async src="https://usergram-cdn.omniscientai.com/tag-app.js"></script>
```

= Send Action Beacon

* Live demo: https://jsfiddle.net/jy0q17mf/
* Event tracking: https://developers.google.com/analytics/devguides/collection/protocol/v1/parameters#events

```html
<script>
 window.i13nData = {
    tagId: 'test',
    tag: {
      gtag: {
        enabled: true,
        downstreams: ['mp']
      },
    },
    nextCallback: function() {
      window.i13n.dispatch(
        'action',
        {
          I13N: {
            action: 'TestClickMenu',
            label: {xxx: 'anything with object / string / array'},
            category: 'TestCategory',
            value: 123
          }
        }
      );
    },
};
</script>
<script async src="https://usergram-cdn.omniscientai.com/tag-app.js"></script>
```