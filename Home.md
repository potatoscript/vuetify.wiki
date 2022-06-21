# Vuetify.js Cheat Sheets:
| Title    | Remark/code  |
| -------------| -----|
| Background Color| `class="red lighten-5 white--text"` this will give you red background with white font |
| Font Color| `class="white--text--darken-4"` |
| Font Size| `class="display-4"` this is the largest font size that we could have|
| Button Component| `<v-btn flat small class="pink white--text">click me</v-btn>` the `flat` will make the background transparent |
| Icon| `<v-btn><v-icon left>email</v-icon><span>email me</span></v-btn>` |
| Round Icon| `<v-btn><v-icon fab left>email</v-icon><span>email me</span></v-btn>` use `fab` |
| [Beakpoints & Visibility](#breakpoints-visibility)| |
| [expansion-panel](#expansion-panel)| |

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