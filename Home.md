# Vuetify.js Cheat Sheets:
| Title    | Remark/code  |
| -------------| -----|
| [expansion-panel](#expansion-panel)| |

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