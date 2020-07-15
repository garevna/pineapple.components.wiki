### main.js

```
import Vue from 'vue'
import App from './App.vue'
import router from './router'
import store from './store'
import vuetify from './plugins/vuetify'

import 'pineapple-styles/css/fonts.scss'
import 'pineapple-styles/css/variables.scss'

Vue.config.productionTip = false

new Vue({
  router,
  store,
  vuetify,
  render: h => h(App)
}).$mount('#app')
```

### App.vue

###### script section only
###### You should add template and styles

```
import { mapState, mapActions } from 'vuex'

import 'pineapple-styles'

/* ... (import global and local components) */

export default {
  name: 'App',
  components: {
    ...
  },
  computed: {
    ...mapState(['viewportWidth'])
  },
  data () {
    return {
      ...
      ready: false,
      page: undefined
    }
  },
  watch: {
    page (val) {
      ...
    }
  },
  methods: {
    ...mapActions({
      getGeneralInfo: 'GET_GENERAL_INFO'
    }),
    ...mapActions('content', {
      getPageContent: 'GET_PAGE_CONTENT'
    }),
    onResize () {
      this.$store.commit('CHANGE_VIEWPORT')
    }
  },
  beforeMount () {
    this.getGeneralInfo()
    this.getPageContent(3)  /* here may be the number of existing resource, not only 3 */
      .then((response) => {
        document.title = response
        this.ready = true
      })
  },
  mounted () {
    this.onResize()
    window.addEventListener('resize', this.onResize, { passive: true })
  },
  beforeDestroy () {
    if (typeof window !== 'undefined') {
      window.removeEventListener('resize', this.onResize, { passive: true })
    }
  }
}
```
