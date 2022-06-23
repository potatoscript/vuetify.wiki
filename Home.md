# Vuetify.js Cheat Sheets:
| Title    | Remark/code  |
| -------------| -----|
| Install Prettier| it will help to rearrange your code|
| Background Color| `class="red lighten-5 white--text"` this will give you red background with white font |
| Font Color| `class="white--text--darken-4"` |
| Font Size| `class="display-4"` this is the largest font size that we could have|
| Button Component| `<v-btn flat small class="pink white--text">click me</v-btn>` the `flat` will make the background transparent |
| Icon| `<v-btn><v-icon left>email</v-icon><span>email me</span></v-btn>` |
| Round Icon| `<v-btn><v-icon fab left>email</v-icon><span>email me</span></v-btn>` use `fab` |
| [Beakpoints & Visibility](#breakpoints-visibility)| |
| [expansion-panel](#expansion-panel)| |
| [extend-card](#extend-card)| |

### breakpoints-visibility
```vue
<v-btn class="hidden-md-and-down">click me</v-btn>
```

[home](#Home)
### expansion-panel
```vue
<expansion-panel
 v-model="panel"
 :selected-tab-flag="selectedTabFlag"
 @changeHeight="handleResize"
 :class="{ hiddenDrawerAll: fullDrawer }"  //this class is for hide the fullDrawer
>
 <template v-slot:expansionContent>
   <extend-card icon="mdi-filter" :title="$t('Common.searchBoxLabel')">
     <template #content>
       <v-card :disabled="searchBoxAvailable" max-width="80%" elevation="0" class="mt-1">
         <v-text-field
                v-model="search"
                dense
                :placeholder="$t('NPRIOT-D-0170.placeholder.searchByFreeword')"
              ></v-text-field>
       </v-card>
     </template>
   </extend-card>
 </template>
 <template #fullScreenBtn>
   <full-screen-display-button v-model="fullDrawer" />
 </template>
</expansion-panel>

<v-row no-gutters justify="end">
 <full-screen-display-button v-if="fullDrawer" v-model="fullDrawer" />
</v-row>
```


[home](#Home)
### extend-card
```vue
<extend-card
  icon="mdi-filter"
  :title="$t('Common.searchBoxLabel')"
  :class="{ hiddenDrawerAll: fullDrawer }"
>
  <template #content>
  </template>
</extend-card>

<script>
import ExtendCard from '~/components/extendCard'
export default {
  layout: 'homeLayout',
  components: {
    ExtendCard
  },
}
```
```vue
<template>
  <v-card class="rounded-xl rounded-b-0">
    <v-card-title class="py-0 card-title">
      <v-row class="py-0">
        <v-col class="py-0">
          <v-icon color="white">{{ icon }}</v-icon>
          {{ title }}
        </v-col>
        <slot name="titleBtn" />
      </v-row>
    </v-card-title>
    <v-card-text class="card-border">
      <slot name="content" />
    </v-card-text>
  </v-card>
</template>

<script>
export default {
  name: 'ExtendCard',
  props: {
    icon: {
      type: String,
      default: 'mdi-square'
    },
    title: {
      type: String,
      default: 'default title'
    }
  },
  data() {
    return {}
  }
}
</script>

<style scoped>
.card-border {
  /*border-width: 2px;
  border-color: #4472c4;*/
  border: solid 2px #4472c4;
  /*border-radius: 24px;*/
}

.card-border.border-fix:after {
  content: '';
  border: solid 2px #4472c4;
  position: absolute;
  border-radius: 24px;
}

.card-title {
  background-color: #4472c4;
  height: 30px;
  color: white;
}
</style>
```
