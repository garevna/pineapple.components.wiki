## Vuex store files

### folder `store`

* **index.js** - static data (general info for all landing pages)

##### index.js

```
import Vue from 'vue'
import Vuex from 'vuex'
import modules from './modules'

Vue.use(Vuex)

export default new Vuex.Store({
  state: {
    host: 'https://api.pineapple.net.au',
    generalInfoEndpoint: 'https://api.pineapple.net.au/content/general',
    contentEndpoint: 'https://api.pineapple.net.au/content',
    mailEndpoint: 'https://api.pineapple.net.au/email/landing',
    emailSubject: '',
    emailText: 'Thank you for your interest in Pineapple NET! A member of our team will be in touch shortly.',
    viewportWidth: window.innerWidth,
    viewportHeight: window.innerHeight,
    plan: 'residential'
  },

  modules,

  mutations: {
    UPDATE_EMAIL_SUBJECT: (state, payload) => { state.emailSubject = payload },
    UPDATE_EMAIL_TEXT: (state, payload) => { state.emailText = payload },
    CHANGE_VIEWPORT: (state) => {
      state.viewportWidth = window.innerWidth
      state.viewportHeight = window.innerHeight
    },
    CHANGE_PLAN: (state, plan) => { state.plan = plan },

    SET_PROPERTY: (state, payload) => {
      Vue.set(payload.object, payload.propertyName, payload.value)
    },
    DELETE_PROPERTY: (state, payload) => {
      Vue.delete(payload.object, payload.propertyName)
    }
  },

  actions: {

    async GET_GENERAL_INFO ({ state, commit }) {
      const generalInfo = await (await fetch(state.generalInfoEndpoint)).json()
      for (const field in generalInfo) {
        commit('SET_PROPERTY', {
          object: state,
          propertyName: field,
          value: generalInfo[field]
        })
      }
    }
  }
})
```

_______________________________________

### folder `modules`
##### subfolder of folder `store`


* **index.js** - export modules
* **content.js** - dynamic data (varies for different pages)

##### index.js

```
const modules = Object

const request = require.context('./', false, /\.store\.js$/)

request.keys().forEach((moduleName) => {
  const name = moduleName.replace(/(\.\/|\.store\.js)/g, '')
  modules[name] = request(moduleName).default || request(moduleName)
})

export default modules
```

##### content.js

```
const state = {}

const getters = {
  contentEndpoint: (state, getters, rootState) => rootState.contentEndpoint
}

const mutations = {
  UPDATE_NAV_BUTTONS: (state, payload) => {
    state.mainNavButtons = payload.mainNavButtons
    state.mainNavSectors = payload.mainNavSectors
  }
}

const actions = {
  async GET_PAGE_CONTENT ({ state, getters, commit }, route) {
    const content = await (await fetch(`${getters.contentEndpoint}/${route}`)).json()
    const { mainNavButtons, mainNavSectors, browserTabTitle, emailSubject, emailText, ...rest } = content
    for (const prop in rest) {
      if (Object.keys(rest[prop]).length === 0) console.log(prop, 'empty!')
      else {
        console.log(prop, rest[prop])
        commit('SET_PROPERTY', {
          object: state,
          propertyName: prop,
          value: rest[prop]
        }, { root: true })
      }
    }
    commit('UPDATE_NAV_BUTTONS', { mainNavButtons, mainNavSectors })
    commit('UPDATE_EMAIL_SUBJECT', emailSubject, { root: true })
    commit('UPDATE_EMAIL_TEXT', emailText, { root: true })
    return browserTabTitle
  }
}

export default {
  namespaced: true,
  state,
  getters,
  actions,
  mutations
}
```

