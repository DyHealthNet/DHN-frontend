<template>
  <v-container class="network-page page-container py-10">
    <v-row>
      <v-col cols="12">
            <div class="hero">
              <div>
                <p class="eyebrow">Network</p>
                <h1 class="title">Network Exploration</h1>
                <p class="subtitle">
                  Dynamically build and investigate the network of associations to confirm existing hypotheses or uncover novel relations.
                </p>
              </div>
            </div>
          </v-col>
        </v-row>

        <div class="filter-toolbar-slot">
          <FilterToolbar :disable-move="true" @change-context="updateData"></FilterToolbar>
        </div>
        <!-- Full Network Statistics: read-only starting point for agnostic exploration.
             Independently fetched (see fetchFullNetworkStatistics/contextValue watcher)
             for the current context subset -- decoupled from whatever density/threshold
             the graph visualization below happens to be using -- so it's available
             before the user has sent anything to the graph or clicked into any node/edge. -->
        <NetworkRankingTabs
          title="Full Network Statistics"
          :subtitle="fullNetworkStatsSubtitle"
          :edges="fullNetworkStatsEdges"
          :nodes="fullNetworkStatsNodes"
          :nodes-by-id="fullNetworkStatsNodesById"
          :interactive="false"
          preranked
        >
          <template #toolbar-actions>
            <v-tooltip location="bottom" max-width="280">
              <template v-slot:activator="{ props }">
                <div v-bind="props">
                  <v-text-field
                    class="mr-1"
                    v-model.number="fullNetworkStatsThreshold"
                    label="P-value threshold"
                    type="number"
                    min="0"
                    max="1"
                    width="180px"
                    step="0.001"
                    density="compact"
                    variant="outlined"
                    hide-details
                    single-line
                  ></v-text-field>
                </div>
              </template>
              <span>Significance Threshold. Only edges with p-value at or below this are counted as significant. Ranking (and each node's weighted degree) is computed over every significant edge.</span>
            </v-tooltip>
            <v-tooltip location="bottom" max-width="280">
              <template v-slot:activator="{ props }">
                <div v-bind="props">
                  <v-select
                    class="mr-1"
                    v-model="fullNetworkStatsTestType"
                    :items="[{ title: 'Nonparametric', value: 'nonparametric' }, { title: 'Parametric', value: 'parametric' }]"
                    label="Test type"
                    density="compact"
                    variant="outlined"
                    hide-details
                    single-line
                    :disabled="contextValue != null"
                    style="max-width: 180px"
                  ></v-select>
                </div>
              </template>
              <span>{{ contextValue != null ? "The selected context's own test type is used while a context is active." : 'Which test type was used for calculating the networ.' }}</span>
            </v-tooltip>
          </template>
        </NetworkRankingTabs>

        <!-- Network Input -->
        <v-card outlined class="mt-4">
           <v-toolbar color="primary-darken-1" density="compact">
            <v-toolbar-title>
              Network Input
              <v-tooltip bottom>
                <template v-slot:activator="{ props }">
                  <v-icon v-bind="props">mdi-information</v-icon>
                </template>
                <span>
                  Find Nodes by their internal ID, display name or description and send them to the Network display.
                </span>
              </v-tooltip>
            </v-toolbar-title>
          </v-toolbar>

          <v-card-text>
            <div class="ma-2">
              <v-row align="center">
                <v-col class="d-flex align-center">
                  <v-text-field
                      v-model="searchText"
                      density="compact"
                      variant="outlined"
                      :clearable="!isReadOnly && (searchText && searchText.length > 0)"
                      label="Select one or a list of nodes"
                      @input="fetchNodeRecommendations($event)"
                      @keydown.arrow-down.prevent="moveFocus('down')"
                      @keydown.arrow-up.prevent="moveFocus('up')"
                      @keydown.enter.prevent="selectFocusedItem"
                      @keydown.esc.prevent="closeDropdown"
                      hide-details
                      class="mb-0"
                      @focus="showDropdown = true"
                      ref="textField"
                      :readonly="isReadOnly"
                      @click:clear="handleClearNodeInput"
                    ><template v-slot:append>
                    <v-btn
                      v-if="isReadOnly"
                      icon
                      @click="editText"
                    >
                      <v-icon color="primary-darken-1">mdi-pencil</v-icon>
                    </v-btn>
                  </template></v-text-field>
                    </v-col>
              </v-row>

              <!-- Dropdown List -->
              <v-row v-if="limitedDropdownNodes.length && !isReadOnly">
                <v-col cols="12">
                  <v-card class="dropdown"
                    v-if="showDropdown && limitedDropdownNodes.length"
                    ref="dropdownMenu"
                    tabindex="0">
                    <v-list>
                      <v-list-item
                            v-for="(item, index) in limitedDropdownNodes"
                            :key="index"
                            @click="addPerDropDown(item)"
                            @mouseover="hoverNode(item)"
                            @mouseleave="hoverNodeLeave"
                            :class="{ 'text-primary': index === activeIndex }"
                            :color="index === activeIndex ? 'primary' : ''"
                            class="d-flex align-center text-truncate"
                          >
                          <!-- Icon Section -->
                          <v-icon
                            class="me-3"
                            size="32"
                            color="transparent"
                          >
                          <v-img
                          :src="getIcon(getPrettyType(item.source_table))"
                          alt="icon"
                          max-width="32"
                          max-height="32"
                          class="me-0 rounded-circle"
                          ></v-img>
                            </v-icon>
                          <!-- Text Section -->
                        <span class="text-subtitle-1">
                          {{`${item.display_name} (${item.id})` }}
                          </span>
                      </v-list-item>
                    </v-list>
                  </v-card>
                </v-col>
              </v-row>

              <!-- Tooltip for Hovered Item (outside dropdown) -->
              <teleport to="body">
                <div v-if="hoveredItem" class="tooltip" :style="tooltipStyle">
                  <strong>ID:</strong> {{ hoveredItem.id }}<br />
                  <strong>Display Name:</strong> {{ hoveredItem.display_name }}<br />
                  <strong>Node Type:</strong> {{ hoveredItem.source_table }}<br />
                  <strong>Description:</strong> {{ hoveredItem.description }}
                </div>
              </teleport>
              <v-row>
                <v-col>
                    <AdvancedSettings :selected-tests="selectedTests"
                                        :signThresh="signThresh"
                                        :disable-selections="disableSelections"
                                        :show-mult-test="true"
                                        :show-header="true"
                                        :use-advanced-title="true"
                                        expansion-panel-variant="default"
                                        header-text="Network Statistics Configuration"
                                        @data-changed="addSettings"
                                        :topNodesNumber="topNodesNumber"
                                        :topPerNodeCount="topPerNodeCount"
                                        :read-only-correction="true"
                                        />
                </v-col>
              </v-row>

              <v-row align="center">
                <v-col cols="12">
                  <v-btn color="primary-darken-1" block class="mt-0 mb-0" @click="sendToNetwork" :loading="showLoading" elevation="1">
                    <v-icon class="my-0 mr-2">mdi-vector-line</v-icon>
                    Send Selected Nodes
                  </v-btn>
                </v-col>
              </v-row>

              <v-row class="align-center my-2">
                <v-col><v-divider></v-divider></v-col>
                <v-col cols="auto" class="text-medium-emphasis">OR</v-col>
                <v-col><v-divider></v-divider></v-col>
              </v-row>

              <v-row>
                <v-col>
                  <WholeNetworkSettings :selected-tests="wholeNetworkTests"
                                        :density="density"
                                        :disable-selections="disableSelections"
                                        expansion-panel-variant="default"
                                        @data-changed="updateWholeNetworkSettings"
                                        />
                </v-col>
              </v-row>

              <v-row align="center">
                <v-col cols="12">
                  <v-btn color="primary-darken-1" block class="mt-0 mb-0" @click="sendWholeNetwork" :loading="showLoading" elevation="1">
                    <v-icon class="my-0 mr-2">mdi-web</v-icon>
                    Send Whole Network
                  </v-btn>
                </v-col>
              </v-row>
            </div>
          </v-card-text>
        </v-card>

        <!-- Network Visualization & Analysis -->
        <v-card outlined class="mt-4" expand>
          <v-toolbar color="primary-darken-1" density="compact">
            <v-toolbar-title>
              Network Visualization & Analysis
              <v-tooltip bottom>
                <template v-slot:activator="{ props }">
                  <v-icon v-bind="props">mdi-information</v-icon>
                </template>
                <span>
                  Here you can request a subnetwork to be shown and explore it using different techniques.
                </span>
              </v-tooltip>
            </v-toolbar-title>
            <v-spacer></v-spacer>
            <v-tabs v-model="visualizationTab" :color="toolbarIconColor" align-tabs="end">
              <v-tab value="visualization">Network</v-tab>
              <v-tab value="tables">
                <v-badge :model-value="tablesTabHighlighted" color="error" dot offset-x="-4" offset-y="-4">
                  Tables
                </v-badge>
              </v-tab>
            </v-tabs>
          </v-toolbar>

          <v-row no-gutters>
            <v-overlay v-model="showLoading" scroll-strategy="none" contained
                        class="d-flex justify-center align-center">
                <v-progress-circular
                    indeterminate
                    color="primary"
                    size="60"
                ></v-progress-circular>
            </v-overlay>
            <v-col cols="4">
              <v-expansion-panels v-model="openPanels" multiple class="scrollable-panels">
                <!-- Network Overview -->
                <v-expansion-panel>
                  <v-expansion-panel-title>
                    <v-icon color="primary-darken-1" size="25" class="ml-0 mr-3 my-0">mdi-information-outline</v-icon>
                    Network Overview</v-expansion-panel-title>
                    <v-expansion-panel-text>
                      <v-card outlined class="network-overview">
                        <v-card-text>
                          <v-row justify="center" align="center" class="mt-2 mb-2">
                            <!-- Nodes -->
                            <v-col cols="6" class="text-center">
                              <v-label class="text-caption">NODES</v-label>
                              <v-sheet color="transparent" class="text-h4 font-weight-bold">
                                {{ networkNodes.length }}
                              </v-sheet>
                            </v-col>
                            <!-- Edges -->
                            <v-col cols="6" class="text-center">
                              <v-label class="text-caption">EDGES</v-label>
                              <v-sheet color="transparent" class="text-h4 font-weight-bold">
                                {{ networkEdges.length }}
                              </v-sheet>
                            </v-col>
                          </v-row>
                          <template v-if="appliedNetworkSettings">
                            <v-divider class="mb-3"></v-divider>
                            <div class="d-flex align-center mb-2">
                              <v-icon color="primary-darken-1" size="20" class="mr-2">
                                {{ appliedNetworkSettings.mode === 'whole' ? 'mdi-web' : 'mdi-vector-line' }}
                              </v-icon>
                              <span class="text-subtitle-2">
                                {{ appliedNetworkSettings.mode === 'whole' ? 'Whole Network' : 'Selected Nodes' }}
                              </span>
                            </div>
                            <div v-for="row in appliedSettingsRows" :key="row.label"
                                 class="d-flex justify-space-between text-body-2 py-1">
                              <span class="text-medium-emphasis mr-2">{{ row.label }}</span>
                              <span class="font-weight-medium text-right">{{ row.value }}</span>
                            </div>
                            <v-alert v-if="appliedSettingsOutdated" type="warning" variant="tonal"
                                     density="compact" class="mt-2 text-caption">
                              {{ appliedNetworkSettings.mode === 'whole'
                                ? 'The Whole Network Settings have changed since this network was loaded. Click Send Whole Network to apply them.'
                                : 'The Network Statistics Configuration has changed. Connect Nodes keeps using the settings shown here; click Send Selected Nodes to start a new network with the new settings.' }}
                            </v-alert>
                          </template>
                        </v-card-text>
                      </v-card>
                    </v-expansion-panel-text>
                </v-expansion-panel>

                <!-- Node Details -->
                <v-expansion-panel>
                  <v-expansion-panel-title>
                    <v-icon color="primary-darken-1" size="25" class="ml-0 mr-3 my-0">mdi-magnify</v-icon>
                    Details</v-expansion-panel-title>
                  <v-expansion-panel-text>
                    <v-autocomplete
                      v-model="searchedNodeId"
                      :items="networkNodeSearchItems"
                      :custom-filter="nodeSearchFilter"
                      label="Search node in network"
                      density="compact"
                      variant="outlined"
                      clearable
                      hide-details
                      @update:model-value="jumpToSearchedNode"
                    ></v-autocomplete>
                    <v-divider class="my-4"></v-divider>
                  <template v-if="displayedElementType === 'node'">
                    <NodeDetails :getIcon="getIcon" :getGroupColor="colorForNodeGroup" :node="displayedElement" />
                    <v-switch
                      v-model="isDetailsNodeSelected"
                      :label="isDetailsNodeSelected ? 'Selected' : 'Not Selected'"
                      @change="toggleNetworkNodeSelection"
                      color="primary"
                      class="ml-2"
                    />
                    <v-btn
                      variant="tonal"
                      color="primary"
                      prepend-icon="mdi-vector-line"
                      class="ml-2"
                      @click="visualizationTab = 'tables'; tablesActiveTab = 'edgesOfNode';"
                    >View edges in Tables</v-btn>
                  </template>
                  <template v-else-if="displayedElementType === 'edge'">
                    <EdgeDetails :edge="displayedElement"/>
                  </template>
                  <p v-else>No element selected. You can inspect a node or an edge by clicking on it.</p>
                </v-expansion-panel-text>
                </v-expansion-panel>

                <!-- Selection -->
                <v-expansion-panel>
                  <v-expansion-panel-title>
                    <v-icon color="primary-darken-1" size="25" class="ml-0 mr-3 my-0">mdi-filter</v-icon>
                    Selection</v-expansion-panel-title>
                  <v-expansion-panel-text>
                    <v-row justify="center" align="center">
                      <v-col cols="auto">
                        <v-switch
                          v-model="selectAll"
                          :label="selectAll ? 'Unselect all' : 'Select All'"
                          @change="toggleALLNetworkNodeSelection"
                          color="primary-darken-1"
                          class="ml-2"
                        />
                      </v-col>
                    </v-row>
                    <v-divider class="my-4"></v-divider>

                    <span v-if="selectedNetworkNodes.length === 0">
                          No node selected. Double click on a node to add it to this panel or select it via the Details panel.
                    </span>
                    <div v-else class="selected-nodes-scroll">
                      <v-table dense>
                        <thead>
                          <tr>
                            <th>Name</th>
                            <th>Type</th>
                            <th>Description</th>
                          </tr>
                        </thead>
                        <tbody>
                          <tr v-for="(node, index) in selectedNetworkNodes" :key="node.id">
                            <td>{{ node.display_name }}</td>
                            <td>{{ this.getPrettyType(node.source_table) }}</td>
                            <td>{{ node.description }}</td>
                          </tr>
                        </tbody>
                      </v-table>
                    </div>
                  </v-expansion-panel-text>
                </v-expansion-panel>

                <!-- Connect Nodes -->
                <v-expansion-panel>
                  <v-expansion-panel-title>
                    <v-icon color="primary-darken-1" size="25" class="ml-0 mr-3 my-0">mdi-transit-connection-variant</v-icon>
                    Connect Nodes
                  </v-expansion-panel-title>
                    <v-expansion-panel-text>
                      <ConnectNodesPanel
                        :selected-node-count="selectedNetworkNodes.length"
                        @connect-individual-node="connectIndividualNode"
                        @connect-group-nodes="connectGroupNodes"
                      />
                    </v-expansion-panel-text>
                </v-expansion-panel>

                <!-- Analysis -->
                <v-expansion-panel>
                  <v-expansion-panel-title>
                    <v-icon color="primary-darken-1" size="25" class="ml-0 mr-3 my-0">mdi-flask-outline</v-icon>
                    Analysis</v-expansion-panel-title>
                  <v-expansion-panel-text>
                    <v-divider class="my-4"></v-divider>
                    <AnalysisPanel
                      :last-network-mode="lastNetworkMode"
                      v-model:selected-algorithm="selectedAlgorithm"
                      :community-algorithms="communityAlgorithms"
                      :algorithm-description="algorithmDescription"
                      :algorithm-uses-resolution="algorithmUsesResolution"
                      :is-clustering-loading="isClusteringLoading"
                      :clustering-active="clusteringActive"
                      :leiden-resolution-min="leidenResolutionMin"
                      :leiden-resolution-max="leidenResolutionMax"
                      v-model:leiden-resolution="leidenResolution"
                      :current-modularity="currentModularity"
                      :current-conductance="currentConductance"
                      :included-node-types-count="includedNodeTypes.size"
                      :community-annotation-status="communityAnnotationStatus"
                      :selected-node-count="selectedNetworkNodes.length"
                      :has-selected-protein="hasSelectedProtein"
                      :has-selected-metabolite="hasSelectedMetabolite"
                      :selected-protein-count="selectedProteinAccessions.length"
                      :selected-metabolite-mapped-count="selectedMetaboliteCount - reactomeUnmappedMetabolites.length"
                      :selected-metabolites-without-chebi-count="selectedMetabolitesWithoutChebi.length"
                      :reactome-unmapped-metabolite-names="reactomeUnmappedMetabolites.map((node) => node.display_name)"
                      :reactome-run-disabled="reactomeRunDisabled"
                      :reactome-enrichment-ran="reactomeEnrichmentRan"
                      :gemini-loading="geminiLoading"
                      :enrichment-loading="enrichmentLoading"
                      :reactome-enrichment-loading="reactomeEnrichmentLoading"
                      @run-clustering="runLeidenClustering"
                      @run-community-annotation="tablesActiveTab = 'communityAnnotation'; runCommunityAnnotation();"
                      @run-gprofiler-enrichment="runProteinEnrichment(); tablesActiveTab = 'enrichment'; enrichmentTab = 'enrichment';"
                      @run-reactome-enrichment="runReactomeEnrichment(); tablesActiveTab = 'enrichment'; enrichmentTab = 'reactomeEnrichment';"
                      @run-gemini-label="runGeminiLabel(); tablesActiveTab = 'nodeSetAnnotation';"
                    />
                  </v-expansion-panel-text>
                </v-expansion-panel>
              </v-expansion-panels>
            </v-col>

            <!-- Put this in its own file -->
            <v-col cols="8" >
              <v-card outlined class="network-container">

              <v-window v-model="visualizationTab">
                <v-window-item value="visualization">

              <!-- Community detection can take a while -- surfaced here (not just the Analysis
                   panel's own button spinner) so it's visible even while that accordion panel is
                   collapsed or the user is looking at the graph. -->
              <v-progress-linear v-if="isClusteringLoading" indeterminate color="primary" height="4" />

              <!-- Card Content -->
              <v-card-text ref="wholeNetwork">
                <!-- Network Visualization -->
                <v-row>
                    <v-col>
                      <div ref="network" id="network" style="height: 550px;">
                        <CosmographGraph
                          ref="graph"
                          :nodes="graphNodes"
                          :edges="edgesForGraph"
                          :physics-on="physics_on"
                          :cluster-field="clusteringActive ? communityField : null"
                          :point-color-fn="computePointColor"
                          :point-size-fn="computePointSize"
                          :link-color-fn="computeLinkColor"
                          :link-width-fn="computeLinkWidth"
                          :background-color="labelColor('background')"
                          :hovered-point-ring-color="labelColor('primary-darken-1')"
                          :unknown-color="labelColor('text')"
                          @point-click="handlePointClick"
                          @link-click="handleLinkClick"
                          @background-click="handleBackgroundClick"
                          @rect-selected="handleAreaSelected"
                          @polygon-selected="handleAreaSelected"
                          @simulation-end="onSimulationEnd"
                          @error="onGraphError"
                        />
                      </div>
                      <!-- Legend: 'rank'/'degree' modes have no discrete groups to
                           swatch -- a gradient bar instead, in the same bottom-left spot. -->
                      <NetworkLegend
                        v-if="nodeColorMode === 'group' || nodeColorMode === 'community'"
                        class="legend"
                        :items="legendItems"
                        :title="legendTitle"
                        selectable
                        @select="selectNodesByGroup"
                      />
                      <GradientLegend
                        v-else-if="nodeColorMode === 'rank'"
                        class="legend"
                        title="Node color: weighted degree"
                        :gradient-css="nodeRankGradientCss"
                        :labels="nodeRankLegendLabels"
                      />
                      <GradientLegend
                        v-else-if="nodeColorMode === 'degree'"
                        class="legend"
                        title="Node color: degree"
                        :gradient-css="nodeDegreeGradientCss"
                        :labels="nodeDegreeLegendLabels"
                      />
                      <!-- Edge legend: bottom-right so it doesn't collide with the
                           node legend above when both are showing at once. -->
                      <GradientLegend
                        v-if="edgeStyleMode !== 'unweighted'"
                        class="edge-legend"
                        :title="edgeStyleLegendTitle"
                        :gradient-css="edgeStyleGradientCss"
                        :labels="edgeStyleLegendLabels"
                      />
                  </v-col>
                </v-row>
              </v-card-text>

              <!-- Card Header -->
              <GraphToolbar
                :physics-on="physics_on"
                @update:physics-on="onPhysicsChange"
                :show-hide-unconnected="true"
                :hide-unconnected="hideUnconnected"
                @update:hide-unconnected="onHideUnconnectedChange"
                @save-image="saveNetworkImage"
                @fit-view="resetView"
              >
                <template #prepend>
                    <v-spacer />
                    <v-btn-toggle
                      v-model="selectionMode"
                      class="mr-3"
                      density="compact"
                      variant="outlined"
                      divided
                      mandatory
                      @update:model-value="applySelectionMode"
                    >
                      <v-tooltip text="Zoom / pan" location="bottom">
                        <template v-slot:activator="{ props }">
                          <v-btn value="zoom" size="small" v-bind="props">
                            <v-icon :color="toolbarIconColor">mdi-cursor-default</v-icon>
                          </v-btn>
                        </template>
                      </v-tooltip>
                      <v-tooltip text="Rectangular selection" location="bottom">
                        <template v-slot:activator="{ props }">
                          <!-- Cosmograph's own rect-selection control icon (from
                               @cosmograph/cosmograph's select-rect button config),
                               reused directly for a consistent look. -->
                          <v-btn value="rect" size="small" v-bind="props">
                            <svg width="20" height="20" viewBox="0 0 96 96" version="1.1" xmlns="http://www.w3.org/2000/svg" :style="{ color: toolbarIconColor, fillRule: 'evenodd', clipRule: 'evenodd', strokeMiterlimit: 2 }">
                              <g fill="none" fill-rule="nonzero" stroke="currentColor" stroke-width="8px">
                                <path d="M92.8,71.003L92.8,83.2L75.058,83.2"/>
                                <path d="M65.014,83.2L34.968,83.2"/>
                                <path d="M24.994,83.2L4,83.2L4,71.003"/>
                                <path d="M4,60.954L4,35.036"/>
                                <path d="M4,25.06L4,11.8L24.994,11.8"/>
                                <path d="M34.968,11.8L65.014,11.8"/>
                                <path d="M75.058,11.8L92.8,11.8L92.8,25.06"/>
                                <path d="M92.8,35.036L92.8,60.954"/>
                              </g>
                            </svg>
                          </v-btn>
                        </template>
                      </v-tooltip>
                      <v-tooltip text="Polygonal selection" location="bottom">
                        <template v-slot:activator="{ props }">
                          <!-- Cosmograph's own polygon-selection control icon (from
                               @cosmograph/cosmograph's select-polygon button config),
                               reused directly for a consistent look. -->
                          <v-btn value="polygon" size="small" v-bind="props">
                            <svg width="20" height="20" viewBox="0 0 24 24" transform="scale(1.15)" xmlns="http://www.w3.org/2000/svg" :style="{ color: toolbarIconColor }">
                              <path fill="currentColor" fill-rule="evenodd" clip-rule="evenodd" d="M21.72.226a1 1 0 0 1 .587.936l-.336 13.583a1 1 0 0 1-.685.924l-8.893 2.948a2.6 2.6 0 0 1-.028.692a2.93 2.93 0 0 1 1.429 1.495c.342.792.33 1.645.198 2.267a1 1 0 0 1-1.956-.417c.07-.328.06-.739-.078-1.056c-.098-.226-.27-.444-.655-.565l-.064.05c-.667.512-1.545.8-2.475.8s-1.808-.288-2.476-.8c-.668-.511-1.165-1.289-1.165-2.224s.497-1.712 1.165-2.224q.232-.178.495-.318L1.782 5.237a1 1 0 0 1 1.092-1.394l11.694 2.146L20.63.402a1 1 0 0 1 1.09-.176m-1.73 13.766l-8.53 2.828a3 3 0 0 0-.22-.185c-.668-.511-1.546-.799-2.476-.799H8.76L4.39 6.154l10.308 1.892a1 1 0 0 0 .859-.248l4.692-4.326zm-12.485 4.23c-.288.22-.382.455-.382.637s.094.416.382.637c.288.22.73.386 1.259.386s.97-.165 1.259-.386c.288-.22.382-.455.382-.637s-.094-.416-.382-.637c-.289-.22-.73-.386-1.26-.386s-.97.165-1.258.386"/>
                            </svg>
                          </v-btn>
                        </template>
                      </v-tooltip>
                    </v-btn-toggle>
                    <v-select
                      :model-value="nodeColorMode"
                      @update:model-value="onNodeColorModeChange"
                      :items="nodeColorModeItems"
                      label="Node color"
                      density="compact"
                      variant="outlined"
                      hide-details
                      class="toolbar-select mr-3"
                      style="max-width: 140px"
                    >
                      <template #item="{ item, props }">
                        <v-tooltip v-if="item.raw.tooltip" :text="item.raw.tooltip" location="end">
                          <template #activator="{ props: tooltipProps }">
                            <v-list-item v-bind="{ ...props, ...tooltipProps }"></v-list-item>
                          </template>
                        </v-tooltip>
                        <v-list-item v-else v-bind="props"></v-list-item>
                      </template>
                    </v-select>
                    <v-select
                      :model-value="edgeStyleMode"
                      @update:model-value="onEdgeStyleModeChange"
                      :items="edgeStyleModeItems"
                      label="Edge color"
                      density="compact"
                      variant="outlined"
                      hide-details
                      class="toolbar-select mr-3"
                      style="max-width: 140px"
                    ></v-select>
                </template>
                <template #append>
                  <v-tooltip v-if="undoEnabled" :text="undoStack.length ? 'Undo last action' : 'Nothing to undo'" location="bottom">
                    <template v-slot:activator="{ props }">
                      <v-btn
                        icon
                        v-bind="props"
                        :disabled="!undoStack.length"
                        @click="undo"
                      >
                        <v-icon class="m-3">mdi-undo</v-icon>
                      </v-btn>
                    </template>
                  </v-tooltip>
                  <v-tooltip text="Clear network" location="bottom">
                    <template v-slot:activator="{ props }">
                      <v-btn
                        icon
                        v-bind="props"
                        @click="clearNetworkWarn=true;"
                      >
                        <v-icon class="m-3">mdi-trash-can-outline</v-icon>
                      </v-btn>
                    </template>
                  </v-tooltip>
                  <v-dialog width="auto" v-model="clearNetworkWarn">
                    <v-card color="primary" rounded="lg">
                      <v-card-title class="headline text-white" >
                        <v-icon class="my-0 mr-2">mdi-information-outline</v-icon>
                        <b>You are about to clear the displayed Network.</b>
                      </v-card-title>
                      <v-card-text class="text-white">
                        Would you like to clear the entire network or keep the selected subnetwork and remove <br>
                        the unselected nodes? You can also cancel this action if you change your mind.
                      </v-card-text>
                      <v-card-actions>
                        <v-btn class="text-white" @click="clearNetwork">Clear all</v-btn>
                        <v-btn class="text-white" @click="clearUnselectedNodes">Clear unselected</v-btn>
                        <v-btn class="text-white" @click="clearNetworkWarn = false">Cancel</v-btn>
                      </v-card-actions>
                    </v-card>
                  </v-dialog>
                </template>
              </GraphToolbar>
              <a ref="downloadLink" style="display: none" :href="imageUrl" :download="downloadFileName"></a>

              <!-- Card Actions
              <v-card-actions>
                <v-btn color="primary" @click="console.log('saveNetwork')" title="Save network to .json and download it">
                  Save Network
                </v-btn>
              </v-card-actions>-->

                </v-window-item>

                <v-window-item value="tables">
                  <v-card-text>
                    <NetworkTablesPanel
                      v-model:active-tab="tablesActiveTab"
                      v-model:enrichment-tab="enrichmentTab"
                      v-model:node-set-annotation-tab="nodeSetAnnotationTab"
                      v-model:neighbors-tab="neighborsSubTab"
                      :graph-nodes="graphNodes"
                      :graph-edges="graphEdges"
                      :nodes-by-id="nodesById"
                      :selected-node-ids="selectedNetworkNodes.map(n => n.id)"
                      :clustering-active="clusteringActive"
                      :community-label-for="communityLabelFor"
                      :displayed-node-id="displayedElementType === 'node' ? displayedElement?.id : null"
                      :neighbor-nodes="recentNeighborNodes"
                      :edges-for-node="edgesForNode"
                      :enrichment-ran="enrichmentRan"
                      :enrichment-results="enrichmentResults"
                      :enrichment-loading="enrichmentLoading"
                      :gprofiler-sub-tab-dismissed="gprofilerSubTabDismissed"
                      :reactome-enrichment-ran="reactomeEnrichmentRan"
                      :reactome-enrichment-results="reactomeEnrichmentResults"
                      :reactome-enrichment-loading="reactomeEnrichmentLoading"
                      :reactome-sub-tab-dismissed="reactomeSubTabDismissed"
                      :gemini-label="geminiLabel"
                      :gemini-loading="geminiLoading"
                      :gemini-sub-tab-dismissed="geminiSubTabDismissed"
                      :community-annotation-status="communityAnnotationStatus"
                      :community-annotation-progress="communityAnnotationProgress"
                      :community-annotation-results="communityAnnotationResults"
                      :tab-highlights="tableSubtabHighlights"
                      @select-node="jumpToSearchedNode"
                      @select-edge="jumpToEdgeSelection"
                      @select-neighbor="jumpToSearchedNode"
                      @toggle-select-node="toggleNodeSelectionById"
                      @close-tab="closeTablesSubTab"
                    />
                  </v-card-text>
                </v-window-item>
              </v-window>
              </v-card>
            </v-col>
          </v-row>
        </v-card>
        <v-row>
          <div class="ma-2">
            <v-snackbar
                v-model="showInfo"
                :color="infoType"
            >
              <v-icon class="my-0 mr-2">
                {{ infoType === 'success' ? 'mdi-check-circle' : infoType === 'error' ? 'mdi-alert-circle' : 'mdi-information-outline' }}
              </v-icon>
              {{ infoText }}

              <template v-slot:actions>
                <v-btn
                    variant="text"
                    @click="showInfo = false"
                >
                  Close
                </v-btn>
              </template>
            </v-snackbar>
          </div>
        </v-row>
  </v-container>
</template>

<script>
import AdvancedSettings from "@/components/AdvancedSettings.vue";
import FilterToolbar from "@/components/FilterToolbar.vue";
import {BASE_URL, isLoading, setIsLoading, setLoadingState, loadingStates} from "@/components/constants.js";
import {darkenHexColor, interpolateHexColor, normalizeInRange, computeEdgeScore, computePercentileRanks, assignGroupColors, getNodeIcon, loadNetworkState, saveNetworkState, capitalizeFirstLetter, drawLegendPanel, clearStaleNetworkContextState} from "../components/network/networkData.js";
import {interpolateRainbow} from 'd3-scale-chromatic';
import NodeDetails from '@/components/network/NodeDetails.vue';
import EdgeDetails from '@/components/network/EdgeDetails.vue';
import NetworkLegend from '@/components/network/NetworkLegend.vue';
import GradientLegend from '@/components/network/GradientLegend.vue';
import CosmographGraph from '@/components/network/CosmographGraph.vue';
import {getCookie} from "@/components/authentication/auth.js";
import StatisticalTestLine from "@/components/StatisticalTestLine.vue";
import NetworkEdgeLine from "@/components/network/NetworkEdgeLine.vue";
import WholeNetworkSettings from "@/components/network/WholeNetworkSettings.vue";
import GraphToolbar from "@/components/network/GraphToolbar.vue";
import AnalysisPanel from "@/components/network/AnalysisPanel.vue";
import ConnectNodesPanel from "@/components/network/ConnectNodesPanel.vue";
import NetworkRankingTabs from "@/components/network/NetworkRankingTabs.vue";
import NetworkTablesPanel from "@/components/network/NetworkTablesPanel.vue";
import {computeWeightedDegree} from "@/components/network/networkRanking.js";
import {useTheme} from 'vuetify';

// Undo (toolbar button + per-action network snapshots) is switched off for now:
// each snapshot JSON-clones the whole network through Vue's reactive proxies,
// which noticeably delays rendering on large networks. Set to true to bring it
// back -- pushUndoSnapshot() and the button are otherwise unchanged.
const UNDO_ENABLED = false;



export default {
  components: {
    StatisticalTestLine, FilterToolbar, AdvancedSettings, NodeDetails, NetworkEdgeLine,
    WholeNetworkSettings, EdgeDetails, GraphToolbar, NetworkLegend, GradientLegend, AnalysisPanel, ConnectNodesPanel,
    NetworkRankingTabs, NetworkTablesPanel, CosmographGraph},
  data() {
    return {
      // context filter
      contextValue: null,
      disableSelections: false,

      // Network Input values
      searchText: "",
      selectedNodes: [],
      typeaheadresult: [],
      dropdownNodes: [],
      debounceTimeout: null,
      typeaheadAbortController: null,
      showDropdown: false,
      isReadOnly: false,  // Boolean flag to track read-only state

      hoveredItem: null,
      tooltipStyle: {},
      activeIndex: -1, // Tracks which item is focused

      imageUrl: null, // Holds the image URL to be downloaded
      imageText: "static-network",

      // Network Visualization & Settings
      showLoading: isLoading,
      networkNodes: [],//test_data["nodes"],
      networkEdges: [],//test_data["edges"],
      _clickTimer: null,
      _lastClickIndex: null,
      _lastClickTime: 0,
      displayedNodes:  null,
      displayedEdges:  null,
      allInternalEdges: [],
      allExternalEdges: [],
      // Undo stack for network-changing actions -- full (nodes, allInternalEdges,
      // settings) snapshots, capped at 3 entries (see pushUndoSnapshot()) rather
      // than a diff/patch system, since a snapshot restore can't be corrupted by
      // an edge case in some per-action inverse logic.
      undoStack: [],
      undoEnabled: UNDO_ENABLED,

      physics_on: true,
      // Graph-only: hides nodes with no edges in the currently displayed
      // network (networkEdges). Selection/rank panels are unaffected -- same
      // convention as the differential-network page's hideUnconnected.
      hideUnconnected: false,
      selectionMode: 'zoom', // 'zoom' | 'rect' | 'polygon' -- see applySelectionMode()
      selectedBorderColor: '', //TODO don't set this in mounted, maybe make it reactive

      displayedElement: null,
      displayedElementType: null,   // 'node' or 'edge'
      isDetailsNodeSelected: false,
      includedNodeTypes: new Set(), // stores type currently present in network for Legend
      searchedNodeId: null, // Details-panel "search node in network" field

      // Node coloring mode: 'group' (node_group/source_table), 'rank' (weighted
      // degree gradient), 'degree' (plain degree gradient), or 'community'
      // (requires clusteringActive). See colorKeyFor/computePointColor.
      // pointColorByFn recomputes color live per point/per render (same as
      // edge coloring), so switching modes is a light applyDesign() refresh,
      // not a full initializeCosmograph() rebuild.
      nodeColorMode: 'group',
      // Cached once per refreshNodeColorState() call (initializeCosmograph(),
      // or a node-color-mode switch) -- group/community's colorKey -> hex
      // lookup, read by computePointColor. Rank/Degree modes don't use this
      // (their colorKey is already the final hex color).
      pointColorMapCache: {},
      // Cached once per initializeCosmograph() rebuild while nodeColorMode is
      // 'rank', so every node's color is normalized against the same min/max
      // instead of recomputing it per node.
      weightedDegreeRange: { min: 0, max: 0 },
      // Same as weightedDegreeRange but for plain (unweighted) degree, while
      // nodeColorMode is 'degree'. See degreeColorFor.
      degreeRange: { min: 0, max: 0 },
      // id -> {degree, weightedDegree} for the currently-displayed graph, computed
      // live via computeWeightedDegree() (same formula/helper NodeRankingTable's
      // "current view" instance already uses) rather than read off each node's own
      // degree/weighted_degree fields -- those only exist when the backend attached
      // them (a 'whole' network fetch), so a node-search/Connect-Node-built network
      // used to show a flat 0 for every node in Rank/Degree mode despite having real
      // edges to compute from. Cached once per refreshNodeColorState() call, same as
      // weightedDegreeRange/degreeRange above.
      nodeDegreeStats: new Map(),
      // Cached once per render pass while edgeStyleMode isn't 'unweighted' --
      // each edge's percentile rank (0-1) by |score| among currently-displayed
      // edges, parallel to networkEdges (null where there's no score). Rank-based
      // rather than min-max so a skewed distribution (e.g. most surviving edges'
      // p-values underflowing to the same near-zero value) still spreads across
      // the full width/color range. See refreshEdgeScoreRange/computeLinkColor.
      edgeScorePercentiles: [],
      // Edge styling mode: 'unweighted' (today's flat width/internal-external
      // color), or sized+colored by a significance score -- 'combined'
      // (-log10(p) * |effect size|), 'pvalue' (-log10(p) only), or 'effect'
      // (|effect size| only, diverging cold/warm by sign). See
      // computeEdgeScore/computeLinkWidth/computeLinkColor.
      edgeStyleMode: 'unweighted',

      // "Neighbors of" tab: the up-to-5 most-recently-clicked nodes, newest first, each its
      // own closable sub-tab (see displayNode/addRecentNeighborNode/closeTablesSubTab). Not
      // persisted across reloads, same as tablesActiveTab/displayedElement.
      recentNeighborNodeIds: [],
      neighborsSubTab: null,

      selectedNetworkNodes: [],
      selectAll: false,
      clearNetworkWarn: false,

      // Left accordion (v-expansion-panels multiple, index-based since panels
      // don't set an explicit `value`): which panels are currently expanded.
      // displayNode()/displayEdge() push the Details panel's index (1) in here
      // so clicking a node/edge -- on the graph canvas or in a ranking table,
      // both of which funnel through those two methods -- unfolds it, without
      // collapsing whatever else the user already had open.
      openPanels: [],

      // Visualization/Tables tab switch (graph card) and, within Tables, which sub-tab is
      // showing -- an Analysis-panel action (node click, enrichment/community-annotation run)
      // pre-selects the relevant Tables sub-tab without forcing the top-level tab away from
      // Visualization.
      visualizationTab: 'visualization',
      tablesActiveTab: 'nodeRanking',
      enrichmentTab: 'enrichment',
      nodeSetAnnotationTab: 'gemini',

      // Top-level Tables tabs (Node Ranking, Edge Ranking, Neighbors of, Enrichment, Node Set
      // Annotation, Community Annotation) are all always present now -- only their sub-tabs
      // (gProfiler/Reactome within Enrichment, Gemini within Node Set Annotation) are
      // individually closable (see closeTablesSubTab), which flips the relevant dismissed flag
      // below until that method is run again, at which point the run-method resets it.
      gprofilerSubTabDismissed: false,
      reactomeSubTabDismissed: false,
      geminiSubTabDismissed: false,

      // Lets the user know new results landed in a Tables sub-tab they aren't
      // currently looking at: lights up the top-level "Tables" tab (header) if
      // they're on the Visualization side, or the specific sub-tab if they're
      // already in Tables but looking at a different one. Cleared by the
      // visualizationTab/tablesActiveTab watchers once they actually navigate
      // to what was highlighted -- see notifyTablesContentProduced().
      tablesTabHighlighted: false,
      tableSubtabHighlights: { edgesOfNode: false, enrichment: false, nodeSetAnnotation: false, communityAnnotation: false },

      // Protein Enrichment (g:Profiler)
      enrichmentLoading: false,
      enrichmentRan: false,
      enrichmentResults: [],

      // Reactome Enrichment (joint UniProt protein + ChEBI-mapped metabolite over-representation)
      reactomeEnrichmentLoading: false,
      reactomeEnrichmentRan: false,
      reactomeEnrichmentResults: [],
      // Metabolites with neither a stored ChEBI xref nor a live UniChem mapping -- populated
      // after a run, distinct from selectedMetabolitesWithoutChebi (known before running).
      reactomeUnmappedMetabolites: [],

      // Gemini community labeling. No separate "ran" flag -- a successful call always
      // returns a label, so geminiLabel != null is already "has a result" (see
      // NodeSetAnnotationResultsPanel.vue), and a failed call surfaces via the page's own
      // error snackbar rather than an empty tab.
      geminiLoading: false,
      geminiLabel: null,

      // Community Annotation (g:Profiler + Reactome + Gemini for every community at the
      // active resolution, run as a background job -- see runCommunityAnnotation()).
      communityAnnotationStatus: 'idle', // 'idle' | 'running' | 'success' | 'error'
      communityAnnotationProgress: null, // {stage: 'gprofiler'|'reactome'|'gemini', completed, total}
      communityAnnotationResults: {},
      // Persisted (see saveState/loadState) so a run survives a reload: the Celery task keeps
      // running server-side regardless of whether this tab is open, and the runId is the only
      // way to reconnect to it afterward.
      communityAnnotationRunId: null,
      communityAnnotationStartedAt: null,
      communityAnnotationPollTimer: null,

      // Score Clustering (biological coherence of the active clustering via a self-hosted
      // DIGEST instance -- see runScoreClustering()). scoreClusteringNodeGroup defaults once
      // scoreClusteringNodeGroups is known (see its watcher below).
      scoreClusteringNodeGroup: null,
      scoreClusteringType: 'gene', // 'gene' | 'disease'
      scoreClusteringTarId: 'uniprot',
      scoreClusteringStatus: 'idle', // 'idle' | 'running' | 'success'
      scoreClusteringResult: null,
      // Persisted (see saveState/loadState) so a run survives a reload, same reasoning as
      // communityAnnotationRunId above.
      scoreClusteringRunId: null,
      scoreClusteringStartedAt: null,
      scoreClusteringPollTimer: null,

      // Advanced Settings (default) values
      selectedTests: { testType: 'parametric', correction: 'bh' },
      // Real correction used to precompute the static (no-context) network's
      // edges -- fetched in mounted() via fetchNetworkConfig(). 'bh' fallback
      // matches today's default in case the fetch fails.
      staticCorrection: 'bh',
      signThresh: 0.01,
      fixThreshold: true,
      topNodesNumber: 5,
      topPerNodeCount: true,

      // Whole Network Settings (default) values
      wholeNetworkTests: { testType: 'parametric', correction: 'bh' },
      density: 0.01,

      // "Full Network Statistics" panel data -- fetched independently of
      // networkNodes/networkEdges (see the contextValue watcher and
      // fetchFullNetworkStatistics()) so its significant-edge ranking (p <= 0.05,
      // filtered/limited server-side) reflects the actual context subset, not
      // whatever density/threshold the graph visualization itself happens to be using.
      fullNetworkStatsNodes: [],
      fullNetworkStatsEdges: [],
      // Own test-type selector, deliberately separate from wholeNetworkTests.testType
      // (which defaults to 'parametric' and drives the graph's own whole-network/Leiden
      // fetches) -- only matters in no-context mode, since a selected context fixes its
      // own test type server-side regardless of this value (see buildSignificantEdgesUrl).
      fullNetworkStatsTestType: 'nonparametric',
      // User-editable p-value threshold for this panel (see the threshold text field
      // above) -- the backend (GetCosmographView's unbounded-significance branch) ranks
      // and computes weighted degree over every edge at or below this, then truncates
      // edges/nodes to their own separate caps (fullNetworkStatsMaxEdges/MaxNodes); the
      // fields below reflect the true (pre-truncation) totals it reports, for
      // fullNetworkStatsSubtitle to surface.
      fullNetworkStatsThreshold: 0.05,
      fullNetworkStatsTotalEdges: 0,
      fullNetworkStatsTotalNodes: 0,
      fullNetworkStatsEdgesTruncated: false,
      fullNetworkStatsNodesTruncated: false,
      fullNetworkStatsMaxEdges: 1000,
      fullNetworkStatsMaxNodes: 10000,
      // Debounce handle for the threshold watcher below -- a free-typed number field
      // shouldn't refetch (a full server-side significance scan) on every keystroke.
      fullNetworkStatsThresholdDebounce: null,
      // Which flow last populated the displayed network -- 'nodes' (node-search
      // "Send to Network") or 'whole' ("Send Whole Network"). Lets addSettings()/
      // updateWholeNetworkSettings() know which fetch to re-run when their
      // respective settings panel changes, so they don't clobber each other's
      // currently-displayed network.
      lastNetworkMode: null,
      // Settings the displayed network was actually built with, captured when a
      // Send button / Connect Nodes request succeeds -- shown in Network Overview.
      // Separate from the live inputs above, which only apply on the next click.
      // Shape: see snapshotNetworkSettings().
      appliedNetworkSettings: null,

      // Community Detection (Leiden clustering) -- only available in 'whole'
      // mode, since the backend endpoint clusters the whole density-filtered
      // network, not an arbitrary node-search-built subgraph.
      clusteringActive: false,
      isClusteringLoading: false,
      // Free-form resolution input (replaces the old preset-slider) -- 0.1-5.0 is a reasonable
      // practical range for Leiden's resolution parameter: below ~0.1 most graphs collapse into
      // one giant community, above ~5 you're mostly fragmenting into near-singletons.
      leidenResolutionMin: 0.1,
      leidenResolutionMax: 5.0,
      leidenResolution: 1.0,
      leidenMeta: {},
      // Algorithm that actually produced the communities currently colored on
      // the graph -- set from the response once a run succeeds, so it stays
      // correct even if the user changes selectedAlgorithm afterward without
      // clicking "Re-run" (selectedAlgorithm is just the dropdown's pending
      // choice; this is "what's actually on screen right now").
      clusteringAlgorithm: null,
      // Community detection algorithm. Only 'leiden' actually uses the
      // resolution slider above -- the others (see algorithmUsesResolution)
      // return one fixed partition regardless of resolution.
      selectedAlgorithm: 'leiden',
      communityAlgorithms: [
        { label: 'Leiden', value: 'leiden', description: 'Modularity optimization with a tunable resolution -- higher values split into more, smaller communities.' },
        { label: 'Louvain', value: 'louvain', description: 'Fast modularity optimization, single partition (no resolution parameter).' },
        { label: 'Infomap', value: 'infomap', description: 'Flow-based clustering that finds communities where a random walker gets "trapped"' },
        { label: 'HSBM', value: 'hsbm', description: 'Hierarchical stochastic block model -- fits a generative block model instead of optimizing modularity, so it can also detect bipartite/disassortative structure.' },
      ],

      // Popup
      showInfo: false,
      infoType: "info", // "error" "success"
      infoText: "",

    };
  },
  computed: {
    // Graph-only cutoff: networkNodes with no edge in networkEdges are dropped
    // when hideUnconnected is on. Every edge in networkEdges already connects
    // two nodes that are both in networkNodes (see filterForNetworkEdges), so
    // this never needs to filter networkEdges itself. Selection panels
    // (selectedNetworkNodes, groupNodesFor, ...) keep reading networkNodes
    // directly -- only what's fed into Cosmograph is trimmed.
    // Network Overview: label/value rows for the settings the displayed network
    // was built with (appliedNetworkSettings), not the live panel inputs.
    appliedSettingsRows() {
      const applied = this.appliedNetworkSettings;
      if (!applied) return [];
      const testTypeLabels = { parametric: 'Parametric', nonparametric: 'Nonparametric' };
      const correctionLabels = { bh: 'Benjamini-Hochberg (BH)', by: 'Benjamini-Yekutieli (BY)' };
      const rows = [
        { label: 'Test type', value: testTypeLabels[applied.testType] ?? applied.testType },
        { label: 'Multiple testing correction', value: correctionLabels[applied.correction] ?? applied.correction },
      ];
      if (applied.mode === 'whole') {
        rows.push({ label: 'Density', value: applied.density });
      } else {
        rows.push({ label: 'Significance threshold', value: applied.signThresh });
        rows.push({
          label: 'Top significant nodes',
          value: `${applied.topNodesNumber} ${applied.topPerNodeCount ? 'per node type' : 'overall'}`,
        });
      }
      if (this.clusteringActive && this.clusteringAlgorithm) {
        const algo = this.communityAlgorithms.find((a) => a.value === this.clusteringAlgorithm)?.label ?? this.clusteringAlgorithm;
        rows.push({
          label: 'Community detection',
          value: this.clusteringAlgorithm === 'leiden' ? `${algo} (resolution ${this.currentResolutionKey})` : algo,
        });
      }
      return rows;
    },
    // True when the panel inputs for the displayed network's mode no longer match
    // what it was built with -- i.e. the user edited settings but hasn't clicked
    // the Send button (or run Connect Nodes) yet.
    appliedSettingsOutdated() {
      const applied = this.appliedNetworkSettings;
      if (!applied) return false;
      const current = this.snapshotNetworkSettings(applied.mode);
      const keys = applied.mode === 'whole'
        ? ['testType', 'correction', 'density']
        : ['testType', 'correction', 'signThresh', 'topNodesNumber', 'topPerNodeCount'];
      return keys.some((key) => applied[key] !== current[key]);
    },
    graphNodes() {
      if (!this.hideUnconnected) return this.networkNodes;
      const connectedIds = new Set();
      for (const edge of this.networkEdges) {
        connectedIds.add(edge.from);
        connectedIds.add(edge.to);
      }
      return this.networkNodes.filter((node) => connectedIds.has(node.id));
    },
    // CosmographGraph wants generic source/target, not this page's own from/to
    // field names -- translated at the boundary rather than inside the shared
    // component.
    edgesForGraph() {
      return this.networkEdges.map((edge) => ({ ...edge, source: edge.from, target: edge.to }));
    },
    // id -> node lookup for the bottom (current view) EdgeRankingTable instance,
    // to resolve from/to ids to display names.
    nodesById() {
      return new Map(this.networkNodes.map((node) => [node.id, node]));
    },
    // Same, but for fullNetworkStatsNodes -- the top instance's own
    // independently-fetched node set, which may not match networkNodes (e.g.
    // stats can be loaded before any graph has been sent).
    fullNetworkStatsNodesById() {
      return new Map(this.fullNetworkStatsNodes.map((node) => [node.id, node]));
    },
    // Surfaces the backend's true (pre-truncation) significant edge/node counts whenever
    // the top max_edges/max_nodes cap actually kicked in -- see fetchFullNetworkStatistics.
    fullNetworkStatsSubtitle() {
      const parts = [`Significant edges only (p ≤ ${this.fullNetworkStatsThreshold}).`];
      if (this.fullNetworkStatsEdgesTruncated) {
        parts.push(`Showing the top ${this.fullNetworkStatsMaxEdges.toLocaleString()} of ${this.fullNetworkStatsTotalEdges.toLocaleString()} significant edges, ranked by significance.`);
      }
      if (this.fullNetworkStatsNodesTruncated) {
        parts.push(`Showing the top ${this.fullNetworkStatsMaxNodes.toLocaleString()} of ${this.fullNetworkStatsTotalNodes.toLocaleString()} nodes, ranked by weighted degree.`);
      }
      return parts.join(' ');
    },
    // Edges of networkEdges restricted to graphNodes -- the edge-side analog of
    // graphNodes, for the "current view" ranking tables below the graph.
    graphEdges() {
      if (!this.hideUnconnected) return this.networkEdges;
      const connectedIds = new Set(this.graphNodes.map((node) => node.id));
      return this.networkEdges.filter((edge) => connectedIds.has(edge.from) && connectedIds.has(edge.to));
    },
    // Resolves recentNeighborNodeIds against the current networkNodes for the "Neighbors of"
    // sub-tabs -- filters out any id that no longer exists (e.g. after narrowing to a
    // subnetwork) rather than rendering a tab for a node that's gone.
    recentNeighborNodes() {
      return this.recentNeighborNodeIds
        .map((id) => this.networkNodes.find((n) => n.id === id))
        .filter(Boolean);
    },
    // Legend entries: whatever groups are actually present in the current network --
    // node_group/source_table has no fixed set of values (see colorForGroup()).
    // Sorted numerically when clustering (so "Community 2" comes before "Community
    // 14"), falling back to string order for plain node-type keys.
    legendGroups() {
      return this.sortLegendKeys(Array.from(this.includedNodeTypes));
    },
    // Render-ready form of legendGroups for NetworkLegend (shared with
    // differential-network.vue) and for the exported-PNG legend panel.
    legendItems() {
      // Rank/Degree modes have no discrete legend (see the on-screen NetworkLegend's
      // own v-if) -- also skipped here so the exported-PNG legend panel stays empty.
      if (this.nodeColorMode === 'rank' || this.nodeColorMode === 'degree') return [];
      return this.legendGroups.map((key) => ({
        key,
        label: this.legendLabel(key),
        color: this.colorForLegendKey(key),
        active: this.isGroupFullySelected(key),
      }));
    },
    // Rank/Degree coloring is computed live from graphEdges (see
    // nodeDegreeStats/refreshNodeColorState) -- with no edges at all there's
    // nothing to derive a degree from, so gate on that rather than requiring
    // backend-attached degree/weighted_degree fields.
    hasDegreeStats() {
      return this.graphEdges.length > 0;
    },
    nodeColorModeItems() {
      const items = [
        { title: 'Group', value: 'group' },
        {
          title: 'Rank',
          value: 'rank',
          disabled: !this.hasDegreeStats,
          tooltip: 'Weighted degree: sum of -log10(p) × |effect size| over each node\'s edges',
        },
        {
          title: 'Degree',
          value: 'degree',
          disabled: !this.hasDegreeStats,
          tooltip: 'Number of edges connected to this node',
        },
      ];
      // Not just disabled -- omitted entirely until community detection has
      // actually been run on the current network (clusteringActive), rather
      // than showing a mode the dropdown can't yet produce anything for.
      if (this.clusteringActive) items.push({ title: 'Community', value: 'community' });
      return items;
    },
    edgeStyleModeItems() {
      return [
        { title: 'Uniform', value: 'unweighted' },
        { title: '-log(p) × |effect size|', value: 'combined' },
        { title: '-log(p)', value: 'pvalue' },
        { title: 'Effect size', value: 'effect' },
        { title: '|Effect size|', value: 'effectAbs' },
      ];
    },
    // Same grey-to-blue scale rankColorFor() itself paints nodes with (see
    // there) -- kept as a CSS gradient string here rather than duplicating the
    // interpolateHexColor calls, since the legend only needs the two endpoints.
    nodeRankGradientCss() {
      return `linear-gradient(to right, ${this.labelColor('chart-grid')}, ${this.labelColor('primary-darken-1')})`;
    },
    // min is always pinned to 0 (see weightedDegreeRange); only the endpoints
    // are labeled -- the bar's own CSS gradient is a plain linear blend, not
    // rankColorFor's log1p curve, so a labeled midpoint would misstate where a
    // given weighted_degree actually falls.
    nodeRankLegendLabels() {
      const max = this.weightedDegreeRange.max;
      if (max <= 0) return ['0', '0'];
      if (max >= 10) return ['0', max.toFixed(0)];
      // weighted_degree (-log10(p) * |effect size|) can be well under 1 for weak
      // associations -- a flat one decimal place rounds a real max like 0.008 down
      // to a misleading "0.0". Scale decimal places to the value's own magnitude
      // (capped at 4) so a non-zero max never displays as zero.
      const decimals = Math.min(4, Math.max(1, 1 - Math.floor(Math.log10(max))));
      return ['0', max.toFixed(decimals)];
    },
    // Same grey-to-blue scale degreeColorFor() itself paints nodes with.
    nodeDegreeGradientCss() {
      return `linear-gradient(to right, ${this.labelColor('chart-grid')}, ${this.labelColor('primary-darken-1')})`;
    },
    // min is always pinned to 0 (see degreeRange); degree is an integer count,
    // so no decimal places needed unlike weighted_degree's own legend.
    nodeDegreeLegendLabels() {
      return ['0', String(this.degreeRange.max)];
    },
    edgeStyleLegendTitle() {
      if (this.edgeStyleMode === 'effect') return 'Edge color: effect size';
      if (this.edgeStyleMode === 'effectAbs') return 'Edge color: |effect size|';
      if (this.edgeStyleMode === 'combined') return 'Edge color: -log(p) × |effect size| (rank)';
      if (this.edgeStyleMode === 'pvalue') return 'Edge color: -log(p) (rank)';
      return '';
    },
    // Same colors computeLinkColor() itself paints edges with. 'effect'/'effectAbs'
    // have a real, fixed domain (sign/magnitude directly meaningful) so their
    // legends get real numeric endpoints; 'combined'/'pvalue' are percentile ranks
    // among whatever's currently displayed, not a fixed value scale, so their
    // legend only labels relative position -- numeric ticks there would imply
    // a fixed scale that doesn't exist and would be actively misleading.
    edgeStyleGradientCss() {
      if (this.edgeStyleMode === 'effect') {
        return `linear-gradient(to right, ${this.labelColor('primary-darken-1')}, ${this.labelColor('background')}, ${this.labelColor('warning')})`;
      }
      if (this.edgeStyleMode === 'effectAbs') {
        return `linear-gradient(to right, ${this.labelColor('chart-grid')}, #000000)`;
      }
      return `linear-gradient(to right, ${this.labelColor('chart-grid')}, ${this.labelColor('chart')})`;
    },
    edgeStyleLegendLabels() {
      if (this.edgeStyleMode === 'effect') return ['-1', '0', '+1'];
      if (this.edgeStyleMode === 'effectAbs') return ['0', '1'];
      // 'pvalue' is purely -log(p), so "significance" is exact; 'combined' folds
      // in |effect size| too, so calling it "significance" would overstate what
      // the rank actually reflects -- "Low"/"High" stays accurate for both.
      if (this.edgeStyleMode === 'pvalue') return ['Least significant', 'Most significant'];
      if (this.edgeStyleMode === 'combined') return ['Low', 'High'];
      return [];
    },
    hasSelectedProtein() {
      return this.selectedNetworkNodes.some((node) => node.source_table === 'protein');
    },
    // UniProt accessions for g:Profiler's query -- display_name holds the
    // accession(s) for protein nodes (semicolon-separated when a protein has
    // multiple isoforms, e.g. "P01042;P01042-2"); isoform suffixes are
    // stripped since g:Profiler expects base accessions.
    selectedProteinAccessions() {
      const accessions = new Set();
      this.selectedNetworkNodes
        .filter((node) => node.source_table === 'protein')
        .forEach((node) => {
          (node.display_name || '')
            .split(';')
            .map((accession) => accession.trim().replace(/-\d+$/, ''))
            .filter(Boolean)
            .forEach((accession) => accessions.add(accession));
        });
      return Array.from(accessions);
    },
    hasSelectedMetabolite() {
      return this.selectedNetworkNodes.some((node) => node.source_table === 'metabolite');
    },
    selectedMetaboliteCount() {
      return this.selectedNetworkNodes.filter((node) => node.source_table === 'metabolite').length;
    },
    // ChEBI ids for Reactome's Analysis Service (it doesn't recognize HMDB directly). x_refs is
    // a single CharField that packs multiple refs as pipe-delimited "prefix.value" pairs (e.g.
    // "hmdb.HMDB0001539|kegg.C00086") -- same convention NodeDetails.vue already parses via
    // generateLink() -- not a JS array and not a single bare value.
    selectedMetaboliteChebiIds() {
      const ids = new Set();
      this.selectedNetworkNodes
        .filter((node) => node.source_table === 'metabolite')
        .forEach((node) => {
          (this.parseXrefs(node.x_refs).chebi || []).forEach((id) => ids.add(id));
        });
      return Array.from(ids);
    },
    selectedMetabolitesWithoutChebi() {
      return this.selectedNetworkNodes.filter((node) => node.source_table === 'metabolite' &&
        !(this.parseXrefs(node.x_refs).chebi || []).length);
    },
    // True only when literally nothing selected has any identifier Reactome could use --
    // gates both the Reactome button itself and its disabled-tooltip reason in AnalysisPanel.
    reactomeRunDisabled() {
      return this.selectedProteinAccessions.length + this.selectedMetaboliteChebiIds.length + this.selectedMetabolitesWithoutChebi.length === 0;
    },
    // Legend heading while clustering is active -- names whichever algorithm
    // actually produced what's on screen (clusteringAlgorithm), not whatever's
    // currently selected in the dropdown. Persisted/restored via saveState()/
    // loadState() so it's still correct after a localStorage reload.
    legendTitle() {
      if (this.nodeColorMode !== 'community' || !this.clusteringAlgorithm) return '';
      const label = this.communityAlgorithms.find((algo) => algo.value === this.clusteringAlgorithm)?.label ?? this.clusteringAlgorithm;
      return `Communities (${label})`;
    },
    algorithmDescription() {
      return this.communityAlgorithms.find((algo) => algo.value === this.selectedAlgorithm)?.description ?? '';
    },
    // Only Leiden's partition actually changes with the resolution parameter --
    // the backend computes the others once and reuses that result for every
    // resolution slot (see RESOLUTION_INDEPENDENT_METHODS in metagraph.py).
    algorithmUsesResolution() {
      return this.selectedAlgorithm === 'leiden';
    },
    // Matches the backend's resolution_to_key(): normalize to 6 decimals, strip
    // trailing zeros/dot, keep at least one decimal place.
    currentResolutionKey() {
      const resolution = this.leidenResolution ?? 1.0;
      let text = parseFloat(resolution).toFixed(6).replace(/0+$/, '').replace(/\.$/, '');
      if (!text.includes('.')) text = text + '.0';
      return text;
    },
    // Names the per-node field (e.g. "community_r1.0") that getLeidenMetagraph()
    // attaches for the currently-selected resolution.
    communityField() {
      return `community_r${this.currentResolutionKey}`;
    },
    currentModularity() {
      return this.leidenMeta?.modularity_by_resolution?.[this.currentResolutionKey];
    },
    currentConductance() {
      return this.leidenMeta?.conductance_by_resolution?.[this.currentResolutionKey];
    },
    // Node types present in the active clustering -- DIGEST only scores one node type per run
    // (see network/views/biodigest_scoring.py), derived from source_table the same way
    // legendKeyFor's non-clustering fallback does, since legendKeyFor itself returns community
    // ids while clusteringActive.
    scoreClusteringNodeGroups() {
      return this.sortLegendKeys(Array.from(new Set(
        this.networkNodes
          .map((node) => (node.source_table ? node.source_table.split('_').pop() : undefined))
          .filter((key) => key !== undefined)
      )));
    },
    scoreClusteringTypeOptions() {
      return [{ title: 'Gene', value: 'gene' }, { title: 'Disease', value: 'disease' }];
    },
    // DIGEST's supported id schemes per category (see evaluation/config.py's
    // SUPPORTED_GENE_IDS/SUPPORTED_DISEASE_IDS in bionetslab/digest).
    scoreClusteringTarIdOptions() {
      return this.scoreClusteringType === 'disease'
        ? [
            { title: 'MONDO', value: 'mondo' },
            { title: 'OMIM', value: 'omim' },
            { title: 'SNOMED CT', value: 'snomedct' },
            { title: 'UMLS', value: 'umls' },
            { title: 'Orphanet', value: 'orpha' },
            { title: 'MeSH', value: 'mesh' },
            { title: 'DOID', value: 'doid' },
            { title: 'ICD-10', value: 'ICD-10' },
          ]
        : [
            { title: 'UniProt (Swiss-Prot)', value: 'uniprot' },
            { title: 'Gene Symbol', value: 'symbol' },
            { title: 'Entrez Gene ID', value: 'entrez' },
            { title: 'Ensembl Gene ID', value: 'ensembl' },
          ];
    },
    // Limit the number of displayed nodes to 5
    limitedDropdownNodes() {
      return this.dropdownNodes.slice(0, 5);
    },
    // Items for the Details panel's "search node in network" field -- searches
    // only the nodes already loaded into the current network (client-side),
    // unlike the Network Input field above which queries the backend. id,
    // description and x_refs ride along on the raw item (not shown in title)
    // so nodeSearchFilter can match against them too.
    networkNodeSearchItems() {
      return this.networkNodes.map((node) => ({
        title: `${node.display_name} (${this.getPrettyType(node.source_table)})`,
        value: node.id,
        id: node.id,
        description: node.description,
        x_refs: node.x_refs,
      }));
    },
    // v-btn-toggle's `color` prop only ever styles the currently-active button
    // (that's how Vuetify indicates the selection), so it can't give every
    // button in the selection-mode toggle a consistent color regardless of which
    // one is active -- bind this directly on each icon instead, bypassing that
    // entirely. Same white/dark inversion as the toolbar itself: primary-darken-1
    // (the toolbar's background) is dark in the light theme and light in the dark
    // theme, so icons need the opposite of the theme's own "text" color to read
    // clearly against it either way.
    toolbarIconColor() {
      return this.$vuetify.theme.global.name === 'dyHealthNetTheme' ? '#FFFFFF' : '#1E1E1E';
    },
    downloadFileName() {
      const currentDate = new Date().toLocaleDateString().replace(/\//g, '-'); // Formatting the date as 'MM-DD-YYYY'
      return `network-image-${this.imageText}-${currentDate}.png`; // Append the date to the filename
    },
  },
  methods: {
    // Network Input methods
    // This should return the last typed string that is following the display names of the selected nodes seperated by commas
    getLastTypedString() {
      console.log("getLastTypedString");
      console.log("searchText: ", this.searchText);
      if (!this.searchText) {
        return null; // If searchText is empty, return an empty string
      }
      // Split by commas, trim whitespace, and return the last part
      const parts = this.searchText.split(",").map((part) => part.trim());
      return parts[parts.length - 1];
    },
    deleteNodesNotInSearchText(){
      this.selectedNodes = this.selectedNodes.filter(node =>
        this.searchText.includes(node.display_name) || this.searchText.includes(node.id)
      );
    },
    async fetchNodeRecommendations(event) {
      if (event && event.inputType) {
        if (event.inputType === "deleteContentBackward" || event.inputType === "deleteContentForward") {
          console.log("Somethings getting deleted");
          this.deleteNodesNotInSearchText();
          console.log("this.selectedNodes", this.selectedNodes);
        }
        else if (event.inputType === "insertText" || event.inputType === "insertFromPaste") {
          const lastChar = this.searchText[this.searchText.length - 1];
          if (lastChar === ",") {
            console.log("Comma was typed.");
            await this.findNodeMatch();
            this.typeaheadresult = [];
            this.hoveredItem = null;
            return;
          }
        }
      }
      const search = this.getLastTypedString();

      // Clear any previous debounce timeout
      if (this.debounceTimeout) clearTimeout(this.debounceTimeout);

      // Set a new debounce timeout
      this.debounceTimeout = setTimeout(async () => {
        if (!search) {
          this.typeaheadresult = [];
          this.hoveredItem = null;
          return;
        }

        // Cancel any still-in-flight typeahead request so a slow older response
        // can't land after (and overwrite) a newer one's results.
        if (this.typeaheadAbortController) this.typeaheadAbortController.abort();
        this.typeaheadAbortController = new AbortController();

        try {
          const csrfToken = getCookie('csrftoken');
          const apiUrl =
                BASE_URL +
                "/network/api/getTypeaheadResults/" +
                "?s=" +
                encodeURIComponent(search) +
                "&c=" +
                (this.contextValue != null ? encodeURIComponent(this.contextValue) : "");

          const response = await fetch(apiUrl, {
            method: 'GET',
            headers: {
              'Content-Type': 'application/json',
              'X-CSRFToken': csrfToken,
            },
            credentials: 'include',
            signal: this.typeaheadAbortController.signal,
          });

          if (!response.ok) throw new Error("Network response was not ok");

          const data = await response.json();

          // Map the response data and filter out already selected nodes
          this.typeaheadresult = Object.entries(data).map(([id, details]) => ({
            id,
            display_name: details.display_name,
            description: details.description,
            source_table: details.source_table,
            data_type: details.data_type,
            x_refs: details.x_refs,
          }));

          this.dropdownNodes = this.typeaheadresult.filter(node =>
            !this.selectedNodes.some(selected => selected && selected.id === node.id)
          );
        } catch (error) {
          if (error.name === "AbortError") return; // superseded by a newer keystroke, not a real failure
          console.error("Error fetching data:", error);
          this.typeaheadresult = [];
          this.dropdownNodes = [];
          this.infoText = "Could not load node suggestions. Please try again.";
          this.infoType = "error";
          this.showInfo = true;
        }
      }, 300); // Debounce delay in milliseconds
    },
    updateSearchText(){
      console.log("updateSearchText");
      const search = this.getLastTypedString();
      console.log("search", search);
      console.log("this.selectedNodes", this.selectedNodes);
      const nodeNames = this.selectedNodes
        .filter(node => node && node.display_name)
        .map(node => node.display_name);
      console.log("searchText", this.searchText);
      console.log("nodeNames", nodeNames);
      this.searchText = nodeNames.length > 0 ? nodeNames.join(", ") + ", " : search;
      console.log("searchText", this.searchText);
    },
    addPerDropDown(item) {
      // Re-join the array into comma-separated searchText
      //this.searchText = searchTextParts.join(', ') + ', ';
      this.deleteNodesNotInSearchText();
      this.selectedNodes.push(item);
      this.updateSearchText();
      this.fetchNodeRecommendations();
      // this.dropdownNodes = [];
      // this.hoverNodeLeave();
      console.log("this.searchText: ", this.searchText)
      console.log("this.selectedNodes: ", this.selectedNodes)

      // Focus the input field and move the cursor to the end
      this.$nextTick(() => {
        const input = this.$refs.textField.$el.querySelector('input');
        input.focus();
        input.setSelectionRange(this.searchText.length, this.searchText.length);
      });
    },
    async fetchNodeMatch(search) {
      if (!search) return [];
      try {
        const csrfToken = getCookie('csrftoken');
        const apiUrl =
                BASE_URL +
                "/network/api/getTypeaheadResults/" +
                "?s=" +
                encodeURIComponent(search) +
                "&c=" +
                (this.contextValue != null ? encodeURIComponent(this.contextValue) : "");
        const response = await fetch(apiUrl, {
          method: 'GET',
          headers: {
            'Content-Type': 'application/json',
            'X-CSRFToken': csrfToken,
          },
          credentials: 'include',
        });

        if (!response.ok) throw new Error("Network response was not ok");

        const data = await response.json();

        // Map response data and filter out already selected nodes
        return Object.entries(data)
          .map(([id, details]) => ({
            id,
            display_name: details.display_name,
            description: details.description,
            source_table: details.source_table,
            x_refs: details.x_refs,
          }))
          .filter(node => !this.selectedNodes.some(selected => selected && selected.id === node.id));
      } catch (error) {
        console.error("Error fetching data:", error);
        this.infoText = "Could not look up that node. Please try again.";
        this.infoType = "error";
        this.showInfo = true;
        return [];
      }
    },
    async findNodeMatch() {
      console.log("findNodeMatch")
      const searchElements = this.searchText.split(',').map(element => element.trim()).slice(0, -1);
      for (const element of searchElements) {
        console.log("curr element", element)
        if (!this.selectedNodes.some(node => node.display_name === element || node.id === element)) {
          console.log("not in selected nodes")
          try {
            const response = await this.fetchNodeMatch(element); // Assume this function exists
            if (response) {
              const match = response[0];
              if (response.length > 1){
                const match_sec = response[1];
                if (match_sec.display_name === element || match_sec.id === element) {
                  console.log("response.length >= 1")
                  this.infoText = "The typed node description is not unique. " +
                      "Please select the desired node from the dropdown menu or use the unique internal id."
                  this.infoType = "info";
                  this.showInfo = true;
                  continue;
                }
              }
              if (match.display_name === element || match.id === element) {
                console.log("match matched")
                console.log("match", match)
                console.log("this.selectedNodes", this.selectedNodes)
                if (!this.selectedNodes.some(node => node.id === match.id)) {
                  this.selectedNodes.push(match); // Add the matched node from backend
                }
              }
            }
          } catch (error) {
            console.error(`Backend search failed for: ${element}`, error);
            this.infoText = "The typed node cannot be found in the database."
            this.infoType =  "info";
            this.showInfo =  true;
          }
        }
      }
      this.updateSearchText();
    },
    hoverNode(item) {
      if (!this.hoveredItem || this.hoveredItem !== item) {
        this.hoveredItem = item;

        if (item) {
          const dropdown = this.$refs.dropdownMenu?.$el; // Accessing the actual DOM element
          const dropdownRect = dropdown.getBoundingClientRect();
          const centerX = (window.innerWidth) / 2; // Center of the page

          // Calculate fixed position: right-center of the dropdown
          this.tooltipStyle = {
            backgroundColor: `rgb(var(--v-theme-primary-darken-1))`,
            color: `rgb(var(--v-theme-surface))`,
            borderRadius: '5px',
            padding: '10px',
            position: 'absolute',
            top: `${dropdownRect.top + dropdownRect.height / 2 + window.scrollY - 80}px`, // Vertically centered
            left: `${centerX}px`,  // Right of the dropdown
            zIndex: 1000,
          };
        }
      }
    },
    hoverNodeLeave() {
      // Hide the tooltip when the item is no longer hovered
      this.hoveredItem = null;
      this.activeIndex = -1;
    },
    getIcon(sourceTable) {
      return getNodeIcon(sourceTable);
    },
    // node_group/source_table has no fixed set of values (see colorForGroup()) --
    // derive the label the same way the color system derives its group key
    // (strip any "cohort_"-style prefix, take the trailing segment) instead of a
    // hardcoded lookup that only recognized the original 6 categories and fell
    // back to a literal "None" for everything else.
    getPrettyType(sourceTable) {
      if (!sourceTable) return 'Unknown';
      return capitalizeFirstLetter(sourceTable.split('_').pop());
    },
    // The legend/coloring key for a node: its community id (while Leiden
    // clustering is active) or its node-type group otherwise. Both
    // includedNodeTypes and groupNodesFor() go through this so the legend,
    // click-to-select, and point coloring all agree on what's currently
    // grouping the network, regardless of mode.
    legendKeyFor(node) {
      if (this.nodeColorMode === 'community') {
        const community = node[this.communityField];
        return community !== undefined && community !== null ? String(community) : 'Unassigned';
      }
      return node.source_table ? node.source_table.split('_').pop() : undefined;
    },
    // colorKey additionally darkens "external" nodes within their group -- a
    // distinction that only exists for node-search-built networks (whole-network
    // nodes are never external), so it's skipped while clustering. Rank/Degree
    // modes bypass legendKeyFor entirely -- there's no discrete legend/grouping
    // key for a continuous gradient, only a per-node color.
    colorKeyFor(node) {
      if (this.nodeColorMode === 'rank') return this.rankColorFor(node);
      if (this.nodeColorMode === 'degree') return this.degreeColorFor(node);
      const key = this.legendKeyFor(node);
      if (!key) return undefined;
      if (this.nodeColorMode === 'community') return key;
      return node.set === 'external' ? `${key}_external` : key;
    },
    // Continuous gradient color for a node's weighted_degree, normalized against
    // weightedDegreeRange (cached once per initializeCosmograph() call so every
    // node in this render compares against the same min/max). Light grey
    // (no/zero weighted_degree, e.g. an isolated node or a node-search-built
    // network that doesn't carry the field at all) up to the theme's
    // primary-darken-1 blue at the top of the range -- pure white blended into
    // the light theme's near-white background too much to read as a color at
    // all, so the low end uses the same visible-but-muted chart-grid grey the
    // edge scale's low end uses (see computeLinkColor). Plain min-max on the raw
    // value -- unlike the edge score, weighted_degree is finite and bounded (no
    // p_value=0/-log10=Infinity case to guard against), so no log/percentile
    // transform is needed to keep the scale well-behaved.
    rankColorFor(node) {
      const value = this.nodeDegreeStats.get(node.id)?.weightedDegree ?? 0;
      const { min, max } = this.weightedDegreeRange;
      const normalized = normalizeInRange(value, min, max);
      return interpolateHexColor(this.labelColor('chart-grid'), this.labelColor('primary-darken-1'), normalized);
    },
    // Same treatment as rankColorFor, but for plain (unweighted) degree.
    degreeColorFor(node) {
      const value = this.nodeDegreeStats.get(node.id)?.degree ?? 0;
      const { min, max } = this.degreeRange;
      const normalized = normalizeInRange(value, min, max);
      return interpolateHexColor(this.labelColor('chart-grid'), this.labelColor('primary-darken-1'), normalized);
    },
    // Community ids read as plain numbers/strings from the backend aren't
    // meaningful on their own -- label them explicitly instead of running them
    // through capitalizeFirstLetter (which is for node-type group names).
    legendLabel(key) {
      return this.nodeColorMode === 'community' ? `Community ${key}` : capitalizeFirstLetter(key);
    },
    labelColor(colorName) {
      // chartjs does not support theme colors so we just directly call the theme color
      if (this.$vuetify.theme.global.name === 'dyHealthNetTheme') {
        return this.$vuetify.theme.themes.dyHealthNetTheme.colors[colorName];
      } else {
        return this.$vuetify.theme.themes.dyHealthNetThemeDark.colors[colorName];
      }

    },
    handleClickOutside(event) {
      if (this.isReadOnly){
        this.closeDropdown()
        return;
      }
      const dropdown = this.$refs.dropdownMenu?.$el; // Accessing the actual DOM element
      const textField = this.$refs.textField?.$el; // Accessing the actual DOM element

      // Check if dropdown and textField are not undefined and if the clicked element is NOT inside either
      if (
        dropdown && !dropdown.contains(event.target) &&
        textField && !textField.contains(event.target)
      ) {
        this.closeDropdown()
        return;
      }
    },
    editText() {
      this.isReadOnly = false;
      //this.searchText = '';  // Optionally clear the input
      //this.selectedNodes = [];  // Optionally clear selected nodes
    },
    handleClearNodeInput(){
      this.searchText = "";
      this.selectedNodes = [];
      this.saveState();
    },
    moveFocus(direction) {
      if (this.isReadOnly) return;
      const length = this.limitedDropdownNodes.length;
      if (direction === "down") {
        this.activeIndex = (this.activeIndex + 1) % length;
      } else if (direction === "up") {
        if (this.activeIndex === -1) {
          this.activeIndex = length - 1;  // Start from the last item if moving up from -1
        } else {
          this.activeIndex = (this.activeIndex - 1 + length) % length;
        }
      }
       if (this.activeIndex === -1) {
         return;
       }
      this.hoverNode(this.limitedDropdownNodes[this.activeIndex]);
    },
    selectFocusedItem() {
      if (this.activeIndex === -1) {
         return;
       }
      const selectedItem = this.limitedDropdownNodes[this.activeIndex];
      if (selectedItem) {
        this.addPerDropDown(selectedItem);
      }
    },
    closeDropdown() {
      this.showDropdown = false;
      this.hoveredItem = null;
      this.activeIndex = -1;
    },
    async sendToNetwork() {
      this.pushUndoSnapshot();
      console.log("this.selectedNetworkNodes", this.selectedNetworkNodes)
      // Community/rank coloring only apply to a 'whole' network fetch -- a fresh
      // node-search network has no community data or weighted_degree on its nodes.
      this.clusteringActive = false;
      this.nodeColorMode = 'group';
      // Send selectedNodes to networkNodes and reset selectedNodes
      this.networkNodes= [];
      // filter selected Nodes for presence in searchText (if user deletes them)
      this.selectedNodes = this.selectedNodes.filter(node =>
        this.searchText.includes(node.display_name) || this.searchText.includes(node.id)
      );
      this.networkNodes = this.selectedNodes.map((node) => ({
          ...node,
          set: "CHRIS", //TODO change to internal/cohort or smth when backend became more modular
        }));
      console.log("this.networkNodes", this.networkNodes)
      // check that all selected nodes are unique and still present in the network
      this.selectedNetworkNodes = this.selectedNetworkNodes
        .filter(node => this.networkNodes.some(networkNode => networkNode.id === node.id))
        .reduce((unique, node) => {
          if (!unique.some(n => n.id === node.id)) {
            unique.push(node);
          }
          return unique;
        }, []);
      console.log("this.selectedNetworkNodes", this.selectedNetworkNodes)
      // make searchText pretty
      const nodeNames = this.selectedNodes
        .filter(node => node && node.display_name)
        .map(node => node.display_name);
      this.searchText = nodeNames.length > 0 ? nodeNames.join(", ") : "";
      this.isReadOnly = true;
      this.closeDropdown();
      //this.selectedNodes = []; // Clear the selection
      // Replace, don't append: drop every previously fetched edge (whole network or
      // earlier Connect Nodes results, possibly under other settings) so nothing
      // from the old network reappears between the newly sent nodes.
      this.allInternalEdges = [];
      this.allExternalEdges = [];
      this.resetCommunityAnnotation();
      this.resetScoreClustering();
      this.filterForNetworkEdges();
      this.lastNetworkMode = 'nodes';
      this.appliedNetworkSettings = this.snapshotNetworkSettings('nodes');

      await this.initializeCosmograph();
      this.finishGraphRebuild();
    },

    // Fetches the entire precomputed network filtered only by test type + density
    // as an alternative to searching for specific nodes above. 
    async sendWholeNetwork() {
      setIsLoading(true);
      this.clusteringActive = false;
      if (this.nodeColorMode === 'community') this.nodeColorMode = 'group';
      try {
        const csrfToken = getCookie('csrftoken');
        const response = await fetch(this.buildWholeNetworkByDensityUrl(), {
          method: 'GET',
          headers: {
            'Content-Type': 'application/json',
            'X-CSRFToken': csrfToken,
          },
          credentials: 'include',
        });

        if (!response.ok) throw new Error("Network response was not ok");
        const data = await response.json();

        // Snapshotted only once the fetch has actually succeeded, so a failed
        // request (network error, backend error) doesn't waste one of the 3
        // undo slots on an action that never changed anything.
        this.pushUndoSnapshot();

        // Whole-network mode replaces the node-search selection entirely.
        this.searchText = "";
        this.selectedNodes = [];
        this.selectedNetworkNodes = [];

        this.networkNodes = (data.points || []).map((point) => ({
          id: point.id,
          display_name: point.label ?? point.id,
          description: point.description ?? "",
          source_table: point.source_table ?? point.type,
          subtype: point.subtype,
          data_type: point.data_type,
          x_refs: point.xrefs,
          set: "CHRIS", //TODO change to internal/cohort or smth when backend became more modular
          degree: point.degree,
          weighted_degree: point.weighted_degree,
        }));
        this.allInternalEdges = (data.links || []).map((link) => ({
          id: link.id,
          from: link.source,
          to: link.target,
          type: link.edge_type,
          set: "cohort (calculated)",
          width: 2,
          p_value: link.p_value,
          effect_size: link.effect_size,
          test_type: link.test_type,
        }));
        this.allExternalEdges = [];
        this.filterForNetworkEdges();
        this.lastNetworkMode = 'whole';
        this.appliedNetworkSettings = this.snapshotNetworkSettings('whole');
        this.isReadOnly = true;
        this.closeDropdown();

        await this.initializeCosmograph();
        this.finishGraphRebuild();
      } catch (error) {
        console.error("Error fetching whole network:", error);
        this.infoText = "Could not load the whole network. Please try again.";
        this.infoType = "error";
        this.showInfo = true;
      }
      setIsLoading(false);
    },
    buildWholeNetworkByDensityUrl() {
      const params = new URLSearchParams();
      params.set('testType', this.wholeNetworkTests.testType);
      params.set('density', String(this.density));
      if (this.contextValue != null) params.set('c', this.contextValue);
      return `${BASE_URL}/metagraph/api/getCosmograph/?${params.toString()}`;
    },

    // "Full Network Statistics" panel: a getCosmograph fetch scoped by
    // significance (threshold) rather than density
    buildWholeNetworkByPvalThreshUrl() {
      const params = new URLSearchParams();
      params.set('testType', this.fullNetworkStatsTestType);
      params.set('threshold', String(this.fullNetworkStatsThreshold));
      // Explicit opt-in into GetCosmographView's ranking/truncation branch (see
      // _rank_and_truncate_significant_network in metagraph.py) -- only this request
      // should ever get the truncated top-N ranking, regardless of what other params
      // it does or doesn't carry.
      params.set('full_network_stats', 'true');
      if (this.contextValue != null) params.set('c', this.contextValue);
      return `${BASE_URL}/metagraph/api/getCosmograph/?${params.toString()}`;
    },
    // Fired by the contextValue watcher (immediate, so it also covers initial
    // load / state restored via loadState()) -- independent of sendWholeNetwork,
    // so switching context updates the stats panel even before the user sends
    // anything to the graph. full_network_stats=true is the explicit opt-in into
    // GetCosmographView's ranking/truncation branch -- points/links come back
    // already limited to the top fullNetworkStatsMaxEdges/MaxNodes respectively, with
    // degree/weighted_degree/rank attached, so NodeRankingTable/EdgeRankingTable
    // are told to trust them as-is (see the `preranked` prop) rather than
    // recomputing over just this truncated slice.
    async fetchFullNetworkStatistics() {
      setLoadingState("isLoadingfullNetworkStats", true)
      try {
        const csrfToken = getCookie('csrftoken');
        const response = await fetch(this.buildWholeNetworkByPvalThreshUrl(), {
          method: 'GET',
          headers: {
            'Content-Type': 'application/json',
            'X-CSRFToken': csrfToken,
          },
          credentials: 'include',
        });
        if (!response.ok) throw new Error("Network response was not ok");
        const data = await response.json();
        this.fullNetworkStatsNodes = (data.points || []).map((point) => ({
          id: point.id,
          display_name: point.label ?? point.id,
          description: point.description ?? "",
          source_table: point.source_table ?? point.type,
          subtype: point.subtype,
          x_refs: point.xrefs,
          degree: point.degree,
          weightedDegree: point.weighted_degree,
          rank: point.rank,
        }));
        this.fullNetworkStatsEdges = (data.links || []).map((link) => ({
          id: link.id,
          from: link.source,
          to: link.target,
          type: link.edge_type,
          p_value: link.p_value,
          effect_size: link.effect_size,
          test_type: link.test_type,
          rank: link.rank,
        }));
        const meta = data.meta || {};
        this.fullNetworkStatsTotalEdges = meta.total_significant_edges ?? this.fullNetworkStatsEdges.length;
        this.fullNetworkStatsTotalNodes = meta.total_significant_nodes ?? this.fullNetworkStatsNodes.length;
        this.fullNetworkStatsEdgesTruncated = !!meta.edges_truncated;
        this.fullNetworkStatsNodesTruncated = !!meta.nodes_truncated;
        this.fullNetworkStatsMaxEdges = meta.max_edges ?? this.fullNetworkStatsMaxEdges;
        this.fullNetworkStatsMaxNodes = meta.max_nodes ?? this.fullNetworkStatsMaxNodes;
      } catch (error) {
        console.error("Error fetching full network statistics:", error);
        this.fullNetworkStatsNodes = [];
        this.fullNetworkStatsEdges = [];
        this.fullNetworkStatsTotalEdges = 0;
        this.fullNetworkStatsTotalNodes = 0;
        this.fullNetworkStatsEdgesTruncated = false;
        this.fullNetworkStatsNodesTruncated = false;
      }
      setLoadingState("isLoadingfullNetworkStats", false)
    },

    // Community Detection (Leiden clustering). Only available in 'whole' mode
    // (see the Analysis panel gating) -- reruns the whole-network fetch through
    // getLeidenMetagraph instead of getCosmograph. Requests only the single
    // resolution currently entered -- the backend computes one clustering per
    // requested resolution (see the `for resolution in resolutions` loop in
    // GetLeidenMetagraphView), so asking for just one instead of a whole preset
    // list is a lot cheaper on larger networks. This also means changing the
    // resolution input no longer recolors instantly (there's nothing to recolor
    // with until it's actually fetched) -- the user has to click "Run"/"Re-run
    // Clustering" again to fetch and apply a different resolution; see
    // runLeidenClustering.
    buildLeidenUrl() {
      // Cluster the network that's actually displayed: the test type/density it
      // was sent with, not whatever has since been typed into Whole Network
      // Settings (those only apply on the next "Send Whole Network").
      const applied = this.appliedNetworkSettings?.mode === 'whole' ? this.appliedNetworkSettings : null;
      const params = new URLSearchParams();
      params.set('testType', applied?.testType ?? this.wholeNetworkTests.testType);
      params.set('density', String(applied?.density ?? this.density));
      params.set('resolutions', String(this.leidenResolution));
      params.set('algorithm', this.selectedAlgorithm);
      if (this.contextValue != null) params.set('c', this.contextValue);
      return `${BASE_URL}/metagraph/api/getLeidenMetagraph/?${params.toString()}`;
    },
    async runLeidenClustering() {
      if (this.lastNetworkMode !== 'whole') return;
      this.isClusteringLoading = true;
      // Community numbering can change on recompute, so any previously-fetched or
      // in-progress Community Annotation / Score Clustering run no longer matches -- discard it.
      this.resetCommunityAnnotation();
      this.resetScoreClustering();
      try {
        const csrfToken = getCookie('csrftoken');
        const response = await fetch(this.buildLeidenUrl(), {
          method: 'GET',
          headers: {
            'Content-Type': 'application/json',
            'X-CSRFToken': csrfToken,
          },
          credentials: 'include',
        });

        if (!response.ok) {
          const errorText = await response.text().catch(() => '');
          throw new Error(errorText || "Network response was not ok");
        }
        const data = await response.json();
        this.pushUndoSnapshot();
        this.leidenMeta = data.meta ?? {};
        // Backend is authoritative on what actually ran (data.meta.algorithm),
        // rather than trusting the request's own selectedAlgorithm.
        this.clusteringAlgorithm = data.meta?.algorithm ?? this.selectedAlgorithm;

        this.selectedNetworkNodes = [];
        this.networkNodes = (data.points || []).map((point) => {
          const node = {
            id: point.id,
            display_name: point.label ?? point.id,
            description: point.description ?? "",
            source_table: point.source_table ?? point.type,
            subtype: point.subtype,
            data_type: point.data_type,
            x_refs: point.xrefs,
            set: "CHRIS",
            degree: point.degree,
            weighted_degree: point.weighted_degree,
          };
          // Carry the requested resolution's community_rX field onto the node
          // (just one now -- see buildLeidenUrl) so coloring/legend/community
          // annotation can read it via communityField.
          for (const key of Object.keys(point)) {
            if (key.startsWith('community_r')) node[key] = point[key];
          }
          return node;
        });
        this.allInternalEdges = (data.links || []).map((link) => ({
          id: link.id,
          from: link.source,
          to: link.target,
          type: link.edge_type,
          set: "cohort (calculated)",
          width: 2,
          p_value: link.p_value,
          effect_size: link.effect_size,
          test_type: link.test_type,
        }));
        this.allExternalEdges = [];
        this.filterForNetworkEdges();
        // leidenResolution is deliberately left as whatever was requested (see
        // buildLeidenUrl) -- only that one resolution's data just came back,
        // so resetting it here would point communityField at a resolution
        // that was never fetched.
        this.clusteringActive = true;
        this.nodeColorMode = 'community';
        this.notifyTablesContentProduced('communityAnnotation');
        this.isReadOnly = true;
        this.closeDropdown();

        // Communities are grouped by the simulation's cluster force (CosmographGraph's
        // clusterField, bound to communityField while clusteringActive) -- which only
        // acts while the simulation runs, so physics is switched on here. The layout
        // starts from scratch so communities form cleanly instead of only drifting
        // out of the previous network's positions.
        this.physics_on = true;
        await this.initializeCosmograph({ freshLayout: true });
        this.finishGraphRebuild();
      } catch (error) {
        console.error("Error running community detection:", error);
        this.infoText = error?.message || "Could not run community detection. Please try again.";
        this.infoType = "error";
        this.showInfo = true;
      }
      this.isClusteringLoading = false;
    },

    // Recomputes state computePointColor()/the legend need for the current
    // nodeColorMode -- called both when the graph is freshly built
    // (initializeCosmograph) and when just the coloring changes
    // (onNodeColorModeChange), since colors are now computed live per point
    // rather than baked into each point's row at upload time.
    refreshNodeColorState() {
      this.includedNodeTypes = new Set(
        this.graphNodes.map((node) => this.legendKeyFor(node)).filter((key) => key !== undefined)
      );

      // Cached once here (rather than per-node) so colorKeyFor/rankColorFor
      // normalize every node in this render against the same min/max. min is
      // always 0 (not the smallest *observed* value) so the gradient's white
      // end consistently means "no weighted degree" -- matching how rankColorFor
      // itself treats a node with no entry in nodeDegreeStats as 0.
      if (this.nodeColorMode === 'rank' || this.nodeColorMode === 'degree') {
        // Same computeWeightedDegree() helper (and edge-weight formula) NodeRankingTable's
        // "current view" instance already uses for the ranking table below the graph --
        // derived live from graphEdges rather than each node's own degree/weighted_degree
        // fields, which only exist when the backend attached them (a 'whole' network
        // fetch), so a node-search/Connect-Node-built network used to show flat 0 here.
        this.nodeDegreeStats = new Map(
          computeWeightedDegree(this.graphNodes, this.graphEdges).map((node) => [node.id, node])
        );
        const weightedDegrees = Array.from(this.nodeDegreeStats.values(), (node) => node.weightedDegree);
        const degrees = Array.from(this.nodeDegreeStats.values(), (node) => node.degree);
        this.weightedDegreeRange = { min: 0, max: weightedDegrees.length ? Math.max(...weightedDegrees) : 0 };
        this.degreeRange = { min: 0, max: degrees.length ? Math.max(...degrees) : 0 };
      }
      // Rank/Degree modes compute each node's final color directly (see
      // colorKeyFor/computePointColor) -- no key -> color map needed, so skip
      // building one.
      this.pointColorMapCache = (this.nodeColorMode === 'rank' || this.nodeColorMode === 'degree')
        ? {}
        : this.buildPointColorMap();
    },

    //Network Visualization
    // Data changed (new network sent, hideUnconnected toggled, clustering run,
    // ...) -- rebuild node/edge color state against the fresh set and hand it
    // to CosmographGraph, which re-uploads (reusing the live instance via
    // setConfig() where it can, per its own comments).
    // options.freshLayout: passed through to CosmographGraph.refreshData() --
    // lay the network out from scratch instead of keeping current positions.
    async initializeCosmograph(options = {}) {
      this.refreshNodeColorState();
      this.refreshEdgeScoreRange();
      // Callers reassign networkEdges (via filterForNetworkEdges()) and call this
      // synchronously right after, with no await in between -- edgesForGraph maps
      // to a brand-new array every time, so CosmographGraph's `edges` prop hasn't
      // been re-rendered from the new value yet when refreshData() would read it
      // (unlike graphNodes, which usually returns the same networkNodes array
      // reference, so that prop is already current). Wait a tick so refreshData()
      // uploads the edges that were actually just computed, not the previous set.
      await this.$nextTick();
      if (this.networkNodes.length === 0) {
        // Cosmograph's setConfig() rejects an empty points array internally
        // (logs "Failed to upload points data: invalid or empty") but doesn't
        // throw and doesn't clear whatever it had rendered before -- refreshData()
        // can't blank the canvas this way, it just silently no-ops, leaving the
        // previous network on screen. Tear the instance down instead so a
        // genuinely empty network actually renders as empty; refreshData()
        // recreates a fresh instance the next time there's real data to show
        // (see CosmographGraph's _runConfigUpdate: no instance -> `new Cosmograph(...)`).
        await this.$refs.graph?.destroy();
      } else {
        await this.$refs.graph?.refreshData(options);
      }
      this.reapplySelection();
      // The native dblclick.zoom interceptor is attached once, on the persistent
      // #network wrapper (see mounted()), which CosmographGraph's own canvas
      // sits inside -- not on the canvas itself, which CosmographGraph may
      // reuse or recreate across data updates.
    },
    // Cosmograph has no native double-click callback: a second click on the
    // same point within 280ms cancels the pending single-click and is treated
    // as a double-click instead.
    handlePointClick(index) {
      const now = Date.now();
      if (this._clickTimer && index === this._lastClickIndex && (now - this._lastClickTime) < 280) {
        clearTimeout(this._clickTimer);
        this._clickTimer = null;
        this.handlePointDoubleClick(index);
        return;
      }
      this._lastClickIndex = index;
      this._lastClickTime = now;
      this._clickTimer = setTimeout(() => {
        this._clickTimer = null;
        this.handlePointSingleClick(index);
      }, 280);
    },
    handlePointSingleClick(index) {
      const node = this.networkNodes.find((n) => n.id === this.$refs.graph?.getPointId(index));
      if (node) this.displayNode(node);
      // displayNode() changed displayedElement -- applyDesign() reads it to decide
      // which point gets the big "currently clicked" treatment (see computePointSize
      // / reapplySelection) and to recompute pointSizeByFn, so it must run after.
      this.applyDesign(false);
      // Center/zoom the camera on whatever's now shown in the Details panel.
      this.centerOnPoint(index);
    },
    // Details panel "search node in network" field: jumping to a result should
    // behave exactly like clicking that node on the canvas -- reuse
    // handlePointSingleClick() rather than duplicating its display/center logic.
    jumpToSearchedNode(nodeId) {
      if (!nodeId) return;
      const index = this.$refs.graph?.getPointIndex(nodeId) ?? -1;
      if (index === -1) return;
      this.handlePointSingleClick(index);
      // Reset for the next search rather than leaving the picked name sitting in
      // the field -- the Details panel below is the source of truth for what's
      // currently displayed, so a stale search value here would just be confusing
      // once the user selects a different node another way (e.g. clicking it).
      this.$nextTick(() => {
        this.searchedNodeId = null;
      });
    },
    // v-autocomplete's default filter only matches the displayed `title`, which
    // doesn't include id/description/x_refs -- custom-filter gets the raw item
    // instead (item.raw), so it can match those too. Mirrors NodeRankPanel's
    // nodeSearchFilter and the backend typeahead's id+name+description search.
    nodeSearchFilter(_itemTitle, query, item) {
      const q = String(query ?? '').toLowerCase();
      if (!q) return true;
      const raw = item?.raw || {};
      const haystack = `${raw.id ?? ''} ${raw.title ?? ''} ${raw.description ?? ''} ${raw.x_refs ?? ''}`.toLowerCase();
      return haystack.includes(q);
    },
    handlePointDoubleClick(index) {
      const node = this.networkNodes.find((n) => n.id === this.$refs.graph?.getPointId(index));
      if (!node) return;
      const existingIndex = this.selectedNetworkNodes.findIndex((n) => n.id === node.id);
      if (existingIndex !== -1) {
        this.selectedNetworkNodes.splice(existingIndex, 1);
      } else {
        this.selectedNetworkNodes.push(node);
      }
      // Double-click is purely a selection toggle -- it doesn't show the node in
      // the Details panel or give it the exclusive "as if selected" highlight/size
      // (that's single-click's job, see handlePointSingleClick/reapplySelection).
      // If this node happens to already be the displayed one (from an earlier
      // single click), clear that so the real selectedNetworkNodes highlight shows
      // through immediately instead of the stale single-node exclusive one.
      if (this.displayedElementType === 'node' && this.displayedElement?.id === node.id) {
        this.displayedElement = null;
        this.displayedElementType = null;
      }
      this.checkSelectAll();
      this.applyDesign();
      this.centerOnPoint(index);
    },
    // Pan-only (no zoom change) center on a single point -- CosmographGraph's
    // panToIndices() also handles the multi-index (edge midpoint) case below,
    // so both centerOnPoint/centerOnEdge just resolve indices and delegate.
    centerOnPoint(index) {
      this.$refs.graph?.panToIndices([index]);
    },
    handleLinkClick(linkIndex) {
      const edge = this.networkEdges.find((e) => e.id === this.$refs.graph?.getLinkId(linkIndex));
      if (!edge) return;
      this.displayEdge(edge);
      // Clears the "currently clicked node" big/highlighted treatment, since the
      // details panel is now showing an edge instead of a node.
      this.applyDesign(false);
      this.centerOnEdge(edge);
    },
    // NetworkRankingTable's Edge tab row click: behaves like clicking the edge
    // directly on the canvas (handleLinkClick) -- show it in the Details panel
    // and center the camera on it -- but the table only knows the edge's id,
    // not a Cosmograph link index, so this resolves the edge first.
    jumpToEdgeSelection(edgeId) {
      if (!edgeId) return;
      const edge = this.networkEdges.find((e) => e.id === edgeId);
      if (!edge) return;
      this.displayEdge(edge);
      this.applyDesign(false);
      this.centerOnEdge(edge);
    },
    // Cosmograph has no "get link position" API -- an edge has no position of
    // its own, so center on the midpoint of its two endpoints instead, using
    // the same pan/center (no zoom change) approach as centerOnPoint.
    centerOnEdge(edge) {
      const index0 = this.$refs.graph?.getPointIndex(edge.from) ?? -1;
      const index1 = this.$refs.graph?.getPointIndex(edge.to) ?? -1;
      if (index0 === -1 || index1 === -1) return;
      this.$refs.graph.panToIndices([index0, index1]);
    },
    // Re-centers and zooms to fit the whole graph -- the toolbar's manual "Reset view"
    // button, same fitView() Cosmograph already calls on its own once the simulation
    // settles with nothing selected.
    resetView() {
      this.$refs.graph?.resetView();
    },
    handleBackgroundClick() {
      this.displayedElement = null;
      this.displayedElementType = null;
      this.applyDesign(false);
    },
    // CosmographGraph's simulation-end emit -- skip the auto re-fit while a
    // node/edge is focused, otherwise this can fire shortly after a click's
    // own centerOnPoint()/centerOnEdge() and immediately zoom back out to the
    // full graph, undoing the "center on this" the click just asked for.
    onSimulationEnd() {
      if (this.displayedElementType !== 'node' && this.displayedElementType !== 'edge') {
        this.$refs.graph?.resetView();
      }
    },
    onGraphError(message) {
      this.infoText = message;
      this.infoType = 'error';
      this.showInfo = true;
    },
    displayNode(node) {
      node.type = this.getPrettyType(node.source_table);
      this.displayedElement = node;
      this.displayedElementType = "node";
      this.isDetailsNodeSelected = this.isNodeInNetworkSelected(node);
      this.openDetailsPanel();
      this.addRecentNeighborNode(node.id);
      this.notifyTablesContentProduced('edgesOfNode');
    },
    // Bumps a node to the front of the "Neighbors of" MRU list (moving it there if already
    // present, rather than duplicating it), capped at 5 -- the 6th push evicts whichever node
    // is now furthest right. Always switches the active sub-tab to the node just clicked.
    addRecentNeighborNode(nodeId) {
      this.recentNeighborNodeIds = [nodeId, ...this.recentNeighborNodeIds.filter((id) => id !== nodeId)].slice(0, 5);
      // Deferred one tick: v-tabs/v-window select by matching `value`, but when an existing tab
      // moves position (this same assignment just reordered the v-for list) and the active
      // value changes in that very same render, Vuetify's tab-indicator/window-transition can
      // resolve against the pre-reorder layout and land the visible content on the wrong pill --
      // intermittently (whichever tab happened to be at the target's old or new index). Letting
      // the reordered list actually render first, then selecting, avoids that.
      this.$nextTick(() => {
        this.neighborsSubTab = nodeId;
      });
    },
    // Every edge incident to the given node, shaped for NodeEdgeTable. Neighbor labels aren't
    // pre-populated on networkEdges entries (only the single currently-displayed edge gets
    // that via displayEdge), so resolve them here the same way displayEdge does.
    edgesForNode(nodeId) {
      return this.networkEdges
        .filter((edge) => edge.from === nodeId || edge.to === nodeId)
        .map((edge) => {
          const neighborId = edge.from === nodeId ? edge.to : edge.from;
          const neighbor = this.networkNodes.find((n) => n.id === neighborId);
          return {
            edge,
            neighborId,
            neighborLabel: neighbor?.display_name ?? neighborId,
            description: neighbor?.description,
            testType: edge.test_type,
            pValue: edge.p_value,
            effectSize: edge.effect_size,
            absEffectSize: edge.effect_size != null ? Math.abs(edge.effect_size) : null,
          };
        });
    },
    displayEdge(edge) {
      const nodeID0 = edge.to;
      const nodeID1 = edge.from;
      const node0 = this.networkNodes.find((node) => node.id === nodeID0);
      const node1 = this.networkNodes.find((node) => node.id === nodeID1);
      edge.node0_descr = node0.description;
      edge.node1_descr = node1.description;
      edge.node0_label = node0.display_name;
      edge.node1_label = node1.display_name;
      edge.node0_type = this.getPrettyType(node0.source_table);
      edge.node1_type = this.getPrettyType(node1.source_table);
      edge.node0_data_type = node0.data_type;
      edge.node1_data_type = node1.data_type;
      edge.node0_color = this.colorForNodeGroup(node0);
      edge.node1_color = this.colorForNodeGroup(node1);
      this.displayedElement = edge;
      this.displayedElementType = "edge";
      this.openDetailsPanel();
    },
    // Unfolds the Details panel (index 1 in the left accordion) without
    // collapsing whichever other panels the user already had open.
    openDetailsPanel() {
      if (!this.openPanels.includes(1)) this.openPanels.push(1);
    },
    // Called whenever a Tables sub-tab gets fresh content (a node click, an
    // enrichment run, a clustering run). If the user isn't on the Tables side
    // at all, light up the top-level "Tables" tab; if they're already there
    // but looking at a different sub-tab, light up that sub-tab instead --
    // either way without yanking them away from whatever they're doing.
    notifyTablesContentProduced(tabKey) {
      if (this.visualizationTab !== 'tables') {
        this.tablesTabHighlighted = true;
      } else if (this.tablesActiveTab !== tabKey) {
        this.tableSubtabHighlights[tabKey] = true;
      }
    },
    // Closes (hides) one of the dismissible Enrichment/Node Set Annotation sub-tabs -- the
    // top-level Tables tabs themselves (Node Ranking, Edge Ranking, Neighbors of, Enrichment,
    // Node Set Annotation, Community Annotation) are always present and aren't closable. Falls
    // back to the sibling sub-tab if the closed one was the active one within its own group.
    closeTablesSubTab(tabKey) {
      if (tabKey === 'gprofiler') {
        this.gprofilerSubTabDismissed = true;
        if (this.enrichmentTab === 'enrichment') this.enrichmentTab = 'reactomeEnrichment';
      } else if (tabKey === 'reactome') {
        this.reactomeSubTabDismissed = true;
        if (this.enrichmentTab === 'reactomeEnrichment') this.enrichmentTab = 'enrichment';
      } else if (tabKey === 'gemini') {
        this.geminiSubTabDismissed = true;
      } else if (tabKey.startsWith('neighbor:')) {
        // Unlike gProfiler/Reactome/Gemini above, closing a neighbor tab has no separate
        // results to keep around -- just drop that node from the MRU list entirely.
        const nodeId = tabKey.slice('neighbor:'.length);
        this.recentNeighborNodeIds = this.recentNeighborNodeIds.filter((id) => id !== nodeId);
        if (this.neighborsSubTab === nodeId) {
          this.neighborsSubTab = this.recentNeighborNodeIds[0] ?? null;
        }
      }
    },
    isNodeInNetworkSelected(node) {
      return this.selectedNetworkNodes.some(existingNode => existingNode.id === node.id);

    },
    toggleNetworkNodeSelection() {
      const index = this.selectedNetworkNodes.findIndex(n => n.id === this.displayedElement.id); // Check for the node by unique identifier (id)

      if (this.isDetailsNodeSelected && index === -1) {
        this.selectedNetworkNodes.push(this.displayedElement);
        this.applyDesign();
      } else if (!this.isDetailsNodeSelected && index !== -1) {
        this.selectedNetworkNodes.splice(index, 1);
      }
      this.checkSelectAll();
    },
    // Selection checkbox in the Node Ranking table -- adds/removes a node from
    // selectedNetworkNodes directly, without going through the Details panel's
    // displayedElement/isDetailsNodeSelected pair.
    toggleNodeSelectionById(nodeId) {
      const node = this.graphNodes.find((n) => n.id === nodeId);
      if (!node) return;
      const index = this.selectedNetworkNodes.findIndex((n) => n.id === nodeId);
      if (index === -1) {
        this.selectedNetworkNodes.push(node);
      } else {
        this.selectedNetworkNodes.splice(index, 1);
      }
      if (this.displayedElement?.id === nodeId) {
        this.isDetailsNodeSelected = index === -1;
      }
      this.applyDesign();
      this.checkSelectAll();
    },
    // (node) => "Community 3" while clustering is active -- reuses the same key/label logic
    // the legend and point coloring already agree on, so the Node Ranking table's Community
    // column never disagrees with what's shown elsewhere.
    communityLabelFor(node) {
      return this.legendLabel(this.legendKeyFor(node));
    },
    toggleALLNetworkNodeSelection(){
      if(this.selectAll) {
        for (const node of this.networkNodes) {
          if (!this.selectedNetworkNodes.includes(node)) {
            this.selectedNetworkNodes.push(node);  // Add the node if it's not already selected
          }
        }
      }
      else{
        this.selectedNetworkNodes = [];
      }
      this.applyDesign();
    },
    async runProteinEnrichment() {
      if (this.selectedProteinAccessions.length === 0) return;
      this.enrichmentLoading = true;
      this.enrichmentRan = false;
      this.enrichmentResults = [];
      this.gprofilerSubTabDismissed = false;
      this.notifyTablesContentProduced('enrichment');
      try {
        const response = await fetch('https://biit.cs.ut.ee/gprofiler/api/gost/profile/', {
          method: 'POST',
          headers: { 'Content-Type': 'application/json' },
          body: JSON.stringify({
            organism: 'hsapiens',
            query: this.selectedProteinAccessions,
            sources: ['GO:BP', 'GO:CC', 'GO:MF', 'KEGG', 'REAC', 'WP'],
            user_threshold: 1,  // no threshold
            significance_threshold_method: 'g_SCS',
            no_evidences: true,
          }),
        });
        if (!response.ok) throw new Error("g:Profiler response was not ok");
        const data = await response.json();
        this.enrichmentResults = (data.result || [])
          .sort((a, b) => a.p_value - b.p_value)
          .slice(0, 20);
        this.infoText = "Protein enrichment (g:Profiler) finished.";
        this.infoType = "success";
        this.showInfo = true;
      } catch (error) {
        console.error("Error running protein enrichment:", error);
        this.infoText = "Could not fetch protein enrichment results from g:Profiler. Please try again.";
        this.infoType = "error";
        this.showInfo = true;
      }
      this.enrichmentRan = true;
      this.enrichmentLoading = false;
    },
    // x_refs packs multiple cross-references into one string for metabolites (e.g. HMDB0012107;HMDB0240635;CHEBI:74535) 
    // joined by ";" individual handling depending on prefix, a prefix can repeat
    // (e.g. multiple secondary HMDB accessions), so each maps to an array, not a single value.
    parseXrefs(xrefsString) {
      const map = {};
      if (typeof xrefsString !== 'string' || !xrefsString) return map;
      xrefsString.split(';').forEach((entry) => {
        if (entry.includes('HMDB')) (map['hmdb'] ??= []).push(entry);
        if (entry.includes('CHEBI:')) {
          const chebiIndex = entry.indexOf(':');
          const prefix = entry.slice(0, chebiIndex).trim().toLowerCase();
          const value = entry.slice(chebiIndex + 1).trim();
          if (!prefix || !value) return;
          (map[prefix] ??= []).push(value);
        }
      });
      return map;
    },
    // UniChem matches HMDB ids by exact string equality against "HMDB" + a zero-padded
    // 7-digit accession (e.g. "HMDB0000148") -- verified directly: the older 5-digit style
    // ("HMDB00148"), a missing/lowercase prefix, or stray whitespace all return zero matches
    // with no error, they just silently find nothing. Node ids come straight from whichever
    // raw column the cohort's data file uses for DATA_LABEL_COLUMNS, so they aren't guaranteed
    // to already be in that exact shape -- normalize before calling out.
    normalizeHmdbId(rawId) {
      const match = String(rawId).trim().match(/^hmdb0*(\d+)$/i);
      if (!match) return null;
      return `HMDB${match[1].padStart(7, '0')}`;
    },
    // Live HMDB -> ChEBI lookup via EBI's UniChem, for metabolites ingested before the
    // chebi_id xref extraction was added (or added via "Send Whole Network", which never
    // carries x_refs at all). UniChem source ids are fixed registry constants: 18 = HMDB,
    // 7 = ChEBI (see https://www.ebi.ac.uk/unichem/api/v1/sources). A compound can map to
    // more than one ChEBI id (e.g. stereoisomers) -- all are kept, same as IMPaLA mapping
    // "lactate" to both its R- and S- forms.
    async mapHmdbToChebi(hmdbId) {
      const normalizedId = this.normalizeHmdbId(hmdbId);
      if (!normalizedId) return [];
      try {
        const response = await fetch('https://www.ebi.ac.uk/unichem/api/v1/compounds', {
          method: 'POST',
          headers: { 'Content-Type': 'application/json' },
          body: JSON.stringify({ type: 'sourceID', compound: normalizedId, sourceID: 18 }),
        });
        if (!response.ok) return [];
        const data = await response.json();
        const compound = (data.compounds || [])[0];
        if (!compound) return [];
        return compound.sources
          .filter((source) => source.shortName === 'chebi')
          .map((source) => source.compoundId.replace(/^CHEBI:/i, ''));
      } catch (error) {
        console.error(`Could not map ${hmdbId} to ChEBI via UniChem:`, error);
        return [];
      }
    },
    // Reactome's Analysis Service auto-detects identifier type per line and treats
    // protein/metabolite as one physical-entity list -- unlike IMPaLA there are no
    // separate per-datatype p-values, just one combined pathway over-representation.
    async runReactomeEnrichment() {
      this.reactomeEnrichmentLoading = true;
      this.reactomeEnrichmentRan = false;
      this.reactomeEnrichmentResults = [];
      this.reactomeUnmappedMetabolites = [];
      this.reactomeSubTabDismissed = false;
      this.notifyTablesContentProduced('enrichment');
      try {
        const chebiIds = [...this.selectedMetaboliteChebiIds];
        const lookups = await Promise.all(
          this.selectedMetabolitesWithoutChebi.map(async (node) => {
            // A "sum composition" species (e.g. a Biocrates lipid like "PC ae C40:3") can list
            // several distinct HMDB ids for the different isomers the assay can't tell apart --
            // map *every* candidate (not just the first hit) and union the resulting ChEBI ids,
            // same convention IMPaLA uses for chiral/ambiguous compounds (e.g. lactate -> both
            // its R- and S- entries) rather than arbitrarily keeping only one.
            // x_refs delimits multiple entries with "|" in some sources and ";" in others (this
            // project's own data uses ";"), and entries are sometimes bare accessions with no
            // "prefix." at all (e.g. "HMDB0000191", not "hmdb.HMDB0000191") -- so every
            // pipe/semicolon-delimited raw segment is tried too, alongside any properly prefixed
            // "hmdb." entries and the node id itself. normalizeHmdbId() rejects non-matches for
            // free, so extra candidates cost nothing but an early-return, not a wasted call.
            const rawSegments = typeof node.x_refs === 'string' ? node.x_refs.split(/[|;]/).map((s) => s.trim()) : [];
            const candidates = [...new Set([...(this.parseXrefs(node.x_refs).hmdb || []), ...rawSegments, node.id])];
            const results = await Promise.all(candidates.map((candidate) => this.mapHmdbToChebi(candidate)));
            const chebiIds = [...new Set(results.flat())];
            return { node, chebiIds };
          }),
        );
        lookups.forEach(({ node, chebiIds: mapped }) => {
          if (mapped.length) {
            chebiIds.push(...mapped);
          } else {
            this.reactomeUnmappedMetabolites.push(node);
          }
        });

        const identifiers = [...this.selectedProteinAccessions, ...chebiIds];
        if (identifiers.length > 0) {
          const response = await fetch('https://reactome.org/AnalysisService/identifiers/projection', {
            method: 'POST',
            headers: { 'Content-Type': 'text/plain' },
            body: identifiers.join('\n'),
          });
          if (!response.ok) throw new Error("Reactome response was not ok");
          const data = await response.json();
          this.reactomeEnrichmentResults = (data.pathways || [])
            .sort((a, b) => a.entities.pValue - b.entities.pValue)
            .slice(0, 20);
        }
        this.infoText = "Reactome enrichment finished.";
        this.infoType = "success";
        this.showInfo = true;
      } catch (error) {
        console.error("Error running Reactome enrichment:", error);
        this.infoText = "Could not fetch enrichment results from Reactome. Please try again.";
        this.infoType = "error";
        this.showInfo = true;
      }
      this.reactomeEnrichmentRan = true;
      this.reactomeEnrichmentLoading = false;
    },
    // Unlike g:Profiler/Reactome above, this goes through our own backend rather than
    // calling a third party directly from the browser -- the Gemini API key is a
    // secret and must stay server-side.
    async runGeminiLabel() {
      if (this.selectedNetworkNodes.length === 0) return;
      this.geminiLoading = true;
      this.geminiLabel = null;
      this.geminiSubTabDismissed = false;
      this.notifyTablesContentProduced('nodeSetAnnotation');
      try {
        const csrfToken = getCookie('csrftoken');
        const response = await fetch(`${BASE_URL}/gemini/api/getGeminiLabel/`, {
          method: 'POST',
          headers: {
            'Content-Type': 'application/json',
            'X-CSRFToken': csrfToken,
          },
          credentials: 'include',
          body: JSON.stringify({ node_ids: this.selectedNetworkNodes.map((node) => node.id) }),
        });
        if (!response.ok) throw new Error("Gemini labeling response was not ok");
        this.geminiLabel = await response.json();
        this.infoText = "Node set annotation finished.";
        this.infoType = "success";
        this.showInfo = true;
      } catch (error) {
        console.error("Error running Gemini labeling:", error);
        this.infoText = "Could not fetch a label from Gemini. Please try again.";
        this.infoType = "error";
        this.showInfo = true;
      }
      this.geminiLoading = false;
    },
    // Kicks off the Community Annotation batch job (g:Profiler + Reactome enrichment, then a
    // single bulk Gemini call grounded in that enrichment) for every community at the active
    // resolution. Runs as a background Celery job (can take several minutes) rather than a
    // blocking request -- see pollCommunityAnnotationStatus.
    async runCommunityAnnotation() {
      const communityKeys = this.legendGroups.filter((key) => key !== 'Unassigned');
      if (communityKeys.length === 0) return;
      this.communityAnnotationStatus = 'running';
      this.communityAnnotationProgress = null;
      this.communityAnnotationResults = {};
      try {
        const csrfToken = getCookie('csrftoken');
        const response = await fetch(`${BASE_URL}/community-annotation/api/runCommunityAnnotation`, {
          method: 'POST',
          headers: {
            'Content-Type': 'application/json',
            'X-CSRFToken': csrfToken,
          },
          credentials: 'include',
          body: JSON.stringify({
            resolution: this.currentResolutionKey,
            communities: Object.fromEntries(
              communityKeys.map((key) => [key, this.groupNodesFor(key).map((node) => node.id)])
            ),
          }),
        });
        if (!response.ok) throw new Error("Community annotation could not be started.");
        const data = await response.json();
        this.communityAnnotationRunId = data.runId;
        this.communityAnnotationStartedAt = Date.now();
        // Persist the runId right away -- the Celery task keeps running server-side
        // regardless of this tab, and the runId is the only way to reconnect to it after
        // a reload (see resumeCommunityAnnotationIfNeeded).
        this.saveState();
        this.pollCommunityAnnotationStatus();
      } catch (error) {
        console.error("Error starting community annotation:", error);
        this.infoText = "Could not start community annotation. Please try again.";
        this.infoType = "error";
        this.showInfo = true;
        this.communityAnnotationStatus = 'idle';
      }
    },
    // Polls the run started by runCommunityAnnotation() (or resumed by
    // resumeCommunityAnnotationIfNeeded()) until it succeeds or fails.
    // giveUpAt (ms epoch, only set on resume-after-reload): Celery reports PENDING
    // identically for "queued, not started yet" and "unknown/expired runId" -- there's no way
    // to tell these apart from the status alone. A run just started by this tab is known-good
    // (no giveUpAt, poll indefinitely); a resumed run gets a generous ceiling so a stale
    // pointer from a past session doesn't spin a loading indicator forever.
    async pollCommunityAnnotationStatus(giveUpAt = null) {
      const runId = this.communityAnnotationRunId;
      if (!runId) return;
      try {
        const response = await fetch(
          `${BASE_URL}/community-annotation/api/runCommunityAnnotationStatus?runId=${encodeURIComponent(runId)}`,
          { credentials: 'include' },
        );
        if (!response.ok) throw new Error("Community annotation status request was not ok");
        const data = await response.json();

        if (data.status === 'SUCCESS') {
          this.communityAnnotationResults = data.result || {};
          this.communityAnnotationProgress = null;
          this.communityAnnotationStatus = 'success';
          this.communityAnnotationRunId = null;
          this.communityAnnotationStartedAt = null;
          this.saveState();
          if (data.reactomeFailed && data.gprofilerFailed) {
            this.infoText = "Community annotation finished. Reactome and g:Profiler were not reachable, so neither was used. Results below are based on node names only.";
            this.infoType = "info";
            this.showInfo = true;
          } else if (data.reactomeFailed) {
            this.infoText = "Community annotation finished. Reactome was not reachable, so it was not used. Results below are based on g:Profiler only.";
            this.infoType = "info";
            this.showInfo = true;
          } else if (data.gprofilerFailed) {
            this.infoText = "Community annotation finished. g:Profiler was not reachable, so it was not used. Results below are based on Reactome only.";
            this.infoType = "info";
            this.showInfo = true;
          } else {
            this.infoText = "Community annotation finished.";
            this.infoType = "success";
            this.showInfo = true;
          }
          return;
        }
        if (data.status === 'FAILURE') {
          throw new Error(data.result || "Community annotation failed.");
        }
        if (data.status === 'PROGRESS' && data.result) {
          this.communityAnnotationProgress = data.result;
        } else if (giveUpAt != null && Date.now() > giveUpAt) {
          this.communityAnnotationStatus = 'idle';
          this.communityAnnotationProgress = null;
          this.communityAnnotationRunId = null;
          this.communityAnnotationStartedAt = null;
          this.saveState();
          return;
        }
        this.communityAnnotationPollTimer = setTimeout(() => this.pollCommunityAnnotationStatus(giveUpAt), 3000);
      } catch (error) {
        console.error("Error polling community annotation status:", error);
        this.infoText = "Could not fetch community annotation results. Please try again.";
        this.infoType = "error";
        this.showInfo = true;
        this.communityAnnotationStatus = 'idle';
        this.communityAnnotationProgress = null;
        this.communityAnnotationRunId = null;
        this.communityAnnotationStartedAt = null;
        this.saveState();
      }
    },
    // Called once from loadState() after it restores a persisted runId -- reconnects to a run
    // that was still going (or had already finished) when the page was last closed/reloaded.
    resumeCommunityAnnotationIfNeeded() {
      if (!this.communityAnnotationRunId || !this.clusteringActive) return;
      this.communityAnnotationStatus = 'running';
      const giveUpAt = (this.communityAnnotationStartedAt ?? Date.now()) + 20 * 60 * 1000;
      this.pollCommunityAnnotationStatus(giveUpAt);
    },
    // Discards any in-progress or finished Community Annotation run -- communities are
    // renumbered on every re-cluster/resolution change, so a stale run must not linger or be
    // reconnected to after the fact.
    resetCommunityAnnotation() {
      clearTimeout(this.communityAnnotationPollTimer);
      this.communityAnnotationStatus = 'idle';
      this.communityAnnotationProgress = null;
      this.communityAnnotationResults = {};
      this.communityAnnotationRunId = null;
      this.communityAnnotationStartedAt = null;
    },
    // Scores the active clustering's biological coherence via a self-hosted DIGEST instance
    // (see network/views/biodigest_scoring.py) for the chosen node type/id scheme. Async job,
    // same submit-then-poll pattern as runCommunityAnnotation() above.
    async runScoreClustering() {
      if (!this.scoreClusteringNodeGroup || !this.scoreClusteringTarId) return;
      this.scoreClusteringStatus = 'running';
      this.scoreClusteringResult = null;
      try {
        const csrfToken = getCookie('csrftoken');
        const response = await fetch(`${BASE_URL}/biodigest/api/scoreClustering`, {
          method: 'POST',
          headers: {
            'Content-Type': 'application/json',
            'X-CSRFToken': csrfToken,
          },
          credentials: 'include',
          body: JSON.stringify({
            clustering: Object.fromEntries(
              this.networkNodes
                .filter((node) => this.legendKeyFor(node) !== 'Unassigned')
                .map((node) => [node.id, this.legendKeyFor(node)])
            ),
            nodeGroup: this.scoreClusteringNodeGroup,
            tarId: this.scoreClusteringTarId,
            type: this.scoreClusteringType,
          }),
        });
        if (!response.ok) {
          const errorBody = await response.json().catch(() => null);
          throw new Error(errorBody?.message || "Clustering scoring could not be started.");
        }
        const data = await response.json();
        this.scoreClusteringRunId = data.runId;
        this.scoreClusteringStartedAt = Date.now();
        // Persist right away -- DIGEST keeps running server-side regardless of this tab, and
        // the runId is the only way to reconnect to it after a reload (see
        // resumeScoreClusteringIfNeeded).
        this.saveState();
        this.pollScoreClusteringStatus();
      } catch (error) {
        console.error("Error starting clustering scoring:", error);
        this.infoText = error?.message || "Could not start clustering scoring. Please try again.";
        this.infoType = "error";
        this.showInfo = true;
        this.scoreClusteringStatus = 'idle';
      }
    },
    // Polls the run started by runScoreClustering() (or resumed by
    // resumeScoreClusteringIfNeeded()) until it succeeds or fails. giveUpAt: see
    // pollCommunityAnnotationStatus's comment -- same PENDING-forever-vs-stale-runId ambiguity.
    async pollScoreClusteringStatus(giveUpAt = null) {
      const runId = this.scoreClusteringRunId;
      if (!runId) return;
      try {
        const response = await fetch(
          `${BASE_URL}/biodigest/api/scoreClusteringStatus?runId=${encodeURIComponent(runId)}`,
          { credentials: 'include' },
        );
        if (!response.ok) throw new Error("Clustering scoring status request was not ok");
        const data = await response.json();

        if (data.status === 'SUCCESS') {
          this.scoreClusteringResult = data.result || null;
          this.scoreClusteringStatus = 'success';
          this.scoreClusteringRunId = null;
          this.scoreClusteringStartedAt = null;
          this.saveState();
          return;
        }
        if (data.status === 'FAILURE') {
          throw new Error(data.result || "Clustering scoring failed.");
        }
        if (giveUpAt != null && Date.now() > giveUpAt) {
          this.scoreClusteringStatus = 'idle';
          this.scoreClusteringRunId = null;
          this.scoreClusteringStartedAt = null;
          this.saveState();
          return;
        }
        this.scoreClusteringPollTimer = setTimeout(() => this.pollScoreClusteringStatus(giveUpAt), 3000);
      } catch (error) {
        console.error("Error polling clustering scoring status:", error);
        this.infoText = "Could not fetch clustering scoring results. Please try again.";
        this.infoType = "error";
        this.showInfo = true;
        this.scoreClusteringStatus = 'idle';
        this.scoreClusteringRunId = null;
        this.scoreClusteringStartedAt = null;
        this.saveState();
      }
    },
    // Called once from loadState() after it restores a persisted runId -- reconnects to a run
    // that was still going (or had already finished) when the page was last closed/reloaded.
    resumeScoreClusteringIfNeeded() {
      if (!this.scoreClusteringRunId || !this.clusteringActive) return;
      this.scoreClusteringStatus = 'running';
      const giveUpAt = (this.scoreClusteringStartedAt ?? Date.now()) + 20 * 60 * 1000;
      this.pollScoreClusteringStatus(giveUpAt);
    },
    // Discards any in-progress or finished scoring run -- communities are renumbered on every
    // re-cluster/resolution change, so a stale run must not linger or be reconnected to after
    // the fact (same reasoning as resetCommunityAnnotation).
    resetScoreClustering() {
      clearTimeout(this.scoreClusteringPollTimer);
      this.scoreClusteringStatus = 'idle';
      this.scoreClusteringResult = null;
      this.scoreClusteringRunId = null;
      this.scoreClusteringStartedAt = null;
    },
    formatScoreValue(value) {
      return typeof value === 'number' ? value.toFixed(4) : '—';
    },
    groupNodesFor(groupKey) {
      return this.networkNodes.filter((node) => this.legendKeyFor(node) === groupKey);
    },
    isGroupFullySelected(groupKey) {
      const groupNodes = this.groupNodesFor(groupKey);
      if (!groupNodes.length) return false;
      return groupNodes.every((node) => this.isNodeInNetworkSelected(node));
    },
    // Legend click: toggle-selects every node of that group, reusing the same
    // selectedNetworkNodes -> applyDesign() pipeline as double-click/Select All,
    // so it feeds the Selection and Connect Nodes panels for free.
    selectNodesByGroup(groupKey) {
      const groupNodes = this.groupNodesFor(groupKey);
      if (!groupNodes.length) return;
      if (this.isGroupFullySelected(groupKey)) {
        const groupIds = new Set(groupNodes.map((node) => node.id));
        this.selectedNetworkNodes = this.selectedNetworkNodes.filter((node) => !groupIds.has(node.id));
      } else {
        for (const node of groupNodes) {
          if (!this.isNodeInNetworkSelected(node)) {
            this.selectedNetworkNodes.push(node);
          }
        }
      }
      this.checkSelectAll();
      this.applyDesign();
    },
    checkSelectAll(){
      if (this.selectedNetworkNodes.length === 0){
        this.selectAll = false;
      } else if (this.selectedNetworkNodes.length === this.networkNodes.length) {
        this.selectAll = true;
      }
    },
    async connectIndividualNode(count=false) {
      // Use the first element of selectedNetworkNodes
      const firstNode = this.selectedNetworkNodes?.[0];

      if (firstNode) {

        if (firstNode.set === "CHRIS") { //TODO change to internal/cohort or smth when backend became more modular
          await this.fetchNodesAndEdges(firstNode, count); // Pass the first node to fetchNodesAndEdges
          this.filterForNetworkEdges();
          await this.initializeCosmograph();
          this.finishGraphRebuild();
        }
      } else {
        console.warn("No nodes in selectedNetworkNodes to process.");
      }
    },
    async connectGroupNodes(minSpanTree) {
      // Check if selectedNetworkNodes is not null/undefined and has at least two elements
      if (this.selectedNetworkNodes && this.selectedNetworkNodes.length > 1) {
        const filteredNodeIds = this.selectedNetworkNodes
            .filter(node => node.set === "CHRIS")  // Filter nodes with .set == "CHRIS"
            .map(node => node.id);  // Extract the node IDs
        if (filteredNodeIds.length === 0) {
          console.warn("No nodes in selectedNetworkNodes to process.");
        }
        await this.fetchNodeGroupEdges(filteredNodeIds, minSpanTree);
        this.filterForNetworkEdges();
        await this.initializeCosmograph();
        this.finishGraphRebuild();
      }
    },
    async fetchNodesAndEdges(node, count=false) {
      setIsLoading(true);
      try {
        const csrfToken = getCookie('csrftoken');
        const nodeID = node.id;
        const type = node.source_table.split("_").pop();
        const settings = this.connectSettings();
        const limit = count ? settings.topNodesNumber : "";
        let funct = "getNetwork"
        if (this.contextValue != null){
          funct = "getNetworkContext"
        }
        const api_string =
          BASE_URL +
          "/network/api/" + funct + "/?q=" +
          encodeURIComponent(nodeID) +
          "&t=" +
          encodeURIComponent(type) +
          "&l=" +
          encodeURIComponent(limit) +
          "&p=" +
          encodeURIComponent(settings.topPerNodeCount) +
          "&s=" +
          settings.signThresh +
            (this.contextValue != null ? "&c=" + encodeURIComponent(this.contextValue) : "") +
          "&o=" +
          encodeURIComponent(JSON.stringify({ testType: settings.testType, correction: settings.correction }));

        const response = await fetch(api_string, {
          method: 'GET',
          headers: {
            'Content-Type': 'application/json',
            'X-CSRFToken': csrfToken
          },
          credentials: 'include',
        });

        if (!response.ok) {
          throw new Error("Network response was not ok");
        }
        const data = await response.json();
        if (data.message != ""){
          this.infoText = data.message;
          this.infoType = "info";
          this.showInfo = true;
        }

        this.pushUndoSnapshot();
        this.startConnectFetch(settings);
        this.setNetworkNodes(data);
      } catch (error) {
        console.error("Error fetching edges:", error);
        this.infoText = "Could not build the network for this node. Please try again.";
        this.infoType = "error";
        this.showInfo = true;
      }
      setIsLoading(false);
    },
    async fetchNodeGroupEdges(nodes, minSpanTree) {
      setIsLoading(true);
      try {
        const csrfToken = getCookie('csrftoken');
        let funct = "getGroupNetwork"
        if (this.contextValue != null){
          funct = "getGroupNetworkContext"
        }
        const settings = this.connectSettings();
        const api_string =
          BASE_URL +
          "/network/api/" + funct + "/?q=" +
          encodeURIComponent(JSON.stringify(nodes)) +
          "&s=" +
          settings.signThresh +
            (this.contextValue != null ? "&c=" + encodeURIComponent(this.contextValue) : "") +
          "&o=" +
          encodeURIComponent(JSON.stringify({ testType: settings.testType, correction: settings.correction })) +
          "&m=" +
          encodeURIComponent(minSpanTree);


        const response = await fetch(api_string, {
          method: 'GET',
          headers: {
            'Content-Type': 'application/json',
            'X-CSRFToken': csrfToken
          },
          credentials: 'include',
        });

        if (!response.ok) {
          throw new Error("Network response was not ok");
        }
        const data = await response.json();
        this.pushUndoSnapshot();
        this.startConnectFetch(settings);
        const nodeSet = new Set(nodes);
        if (minSpanTree){
          const edgeIdsToRemove = new Set(
            this.networkEdges
              .filter(edge => nodeSet.has(edge.from) && nodeSet.has(edge.to))
              .map(edge => edge.id)
          );
          this.networkEdges = this.networkEdges.filter(edge => !edgeIdsToRemove.has(edge.id));
          this.allInternalEdges = this.networkEdges;
        }
        if (data.message != ""){
          this.infoText = data.message;
          this.infoType = "info";
          this.showInfo = true;
        }
        this.setNetworkNodes(data);


      } catch (error) {
        console.error("Error fetching edges:", error);
        this.infoText = "Could not build the network for this selection. Please try again.";
        this.infoType = "error";
        this.showInfo = true;
      }
      setIsLoading(false);
    },
    setNetworkNodes(data){
      //console.log("data ", data)

      // Merging a "Connect Nodes" fetch's nodes/edges into whatever's currently
      // displayed changes the graph out from under lastNetworkMode -- e.g. a
      // 'whole' network is no longer the untouched whole network once extra
      // nodes are spliced in, so gates like the Analysis panel's Leiden
      // clustering (only valid for an unmodified whole-network fetch) must stop
      // showing it as available.
      this.lastNetworkMode = null;

      const nodes = data.Nodes;
      // Get existingNodeIds beforehand as set for faster loop
      const existingNodeIds = new Set(this.networkNodes.map((locnode) => locnode.id));

      for (const key in nodes) {
        if (Array.isArray(nodes[key])) {
          nodes[key].forEach((node) => {
            if (!existingNodeIds.has(node.id)) {
              node.set = "CHRIS"; //TODO change to internal/cohort or smth when backend became more modular
              this.networkNodes.push(node);
              existingNodeIds.add(node.id); // Track new node
            }
          });
        }
      }

      // add edges to the network
      const internalEdges = data.Edges;
      const externalEdges = data["External Edges"];

      // Get existing*EdgeIds beforehand as set for faster loop
      const existingInternalEdgeIds = new Set(this.allInternalEdges.map((edge) => edge.id));
      const existingExternalEdgeIds = new Set(this.allExternalEdges.map((edge) => edge.id));

      for (const key in internalEdges) {
        if (Array.isArray(internalEdges[key])) {
          internalEdges[key].forEach((edge) => {
            const renamedEdge = {
              ...edge,
              from: edge.source ?? edge.node_id_1,
              to: edge.target ?? edge.node_id_2,
            };
            if (!existingInternalEdgeIds.has(edge.id)) {
              this.allInternalEdges.push({
                ...renamedEdge,
                type: key,
                set: "cohort (calculated)",
                width: 2, //Math.min(Math.max(-Math.log10(renamedEdge.p_value) * 2, 0.01), 10), // TODO: adjust width
              });
              existingInternalEdgeIds.add(edge.id);
            }
          });
        }
      }
      externalEdges.forEach((edge) => {
        if (!existingExternalEdgeIds.has(edge.id)) {
          this.allExternalEdges.push({
            ...edge,
            set: "external",
            to: edge.source_cohort_id,
            from: edge.target_cohort_id,
            width: 0.03,
          });
          existingExternalEdgeIds.add(edge.id);
        }
      });
    },
    filterForNetworkEdges() {
      const networkNodeIds = new Set(this.networkNodes.map((node) => node.id));
      const uniqueEdges = new Set();

      const isValidEdge = (edge) =>
        networkNodeIds.has(edge.from) && networkNodeIds.has(edge.to);

      // Filter and process all edges in one step
      // (rendering style for 'external' edges is applied via linkColorByFn/renderWidth
      // in initializeCosmograph(), not baked into the data model here)
      this.networkEdges = [
        ...this.allInternalEdges.filter(isValidEdge),
        ...this.allExternalEdges.filter(isValidEdge),
      ].filter((edge) => {
        // Use a consistent key format for undirected edges
        const key = edge.from < edge.to ? `${edge.from}-${edge.to}` : `${edge.to}-${edge.from}`;
        if (!uniqueEdges.has(key)) {
          uniqueEdges.add(key);
          return true;
        }
        return false;
      });
    },
    // Reflects selectedNetworkNodes onto the live Cosmograph selection. Doesn't
    // touch setConfig()/data at all, so it's safe to call right after construction
    // (before the instance's own initial data upload has settled) as well as after
    // every selection change.
    // The currently-displayed node (single click, not necessarily in
    // selectedNetworkNodes) gets the same crossfilter "selected" dimming
    // treatment as a real multi-select, without actually joining
    // selectedNetworkNodes / the Selection panel.
    reapplySelection() {
      if (!this.$refs.graph) return;
      // While a rect/polygon selection tool is active, don't reassert our own
      // point-selection constraint here. Cosmograph's crossfilter intersects a
      // new drag with whatever's already selected, so re-imposing selectedNetworkNodes
      // after every drag (handleAreaSelected -> applyDesign -> here) meant each
      // subsequent selection could only narrow further within the last one, never
      // reach the full graph again -- "selection of selection". applySelectionMode()
      // clears the constraint when entering rect/polygon mode and calls this again
      // to reassert it once back in zoom mode.
      if (this.selectionMode !== 'zoom') return;
      // A displayed node or edge (single- or double-clicked, shown in the Details panel)
      // is an *exclusive* highlight -- the node plus its direct neighbors, or an edge's
      // two endpoints (and, since selectPoints() also un-dims links between two selected
      // points, the edge connecting them) -- standing in for whatever the real
      // selectedNetworkNodes highlight would otherwise be. Clicking away from either
      // (background) clears displayedElement, which falls through to the real
      // multi-select highlight again.
      let selectedIndices;
      if (this.displayedElementType === 'node' && this.displayedElement) {
        const clickedIndex = this.$refs.graph.getPointIndex(this.displayedElement.id);
        selectedIndices = clickedIndex === -1
          ? []
          : [clickedIndex, ...this.$refs.graph.getConnectedPointIndices(clickedIndex)];
      } else if (this.displayedElementType === 'edge' && this.displayedElement) {
        // Same exclusive-highlight treatment for a clicked edge: select its two endpoint
        // nodes so selectPoints() un-dims them plus the link between them (the edge itself).
        const edge = this.displayedElement;
        selectedIndices = [this.$refs.graph.getPointIndex(edge.from), this.$refs.graph.getPointIndex(edge.to)]
          .filter((i) => i !== -1);
      } else {
        const ids = new Set(this.selectedNetworkNodes.map((n) => n.id));
        selectedIndices = Array.from(ids)
          .map((id) => this.$refs.graph.getPointIndex(id))
          .filter((i) => i !== -1);
      }
      this.$refs.graph.selectIndices(selectedIndices);
    },
    // The currently-displayed node (see reapplySelection) also renders much larger
    // than the rest -- the previous ring-based "what's clicked" indicator was too
    // subtle to notice, size is not.
    computePointSize(node) {
      const isDisplayed =
        this.displayedElementType === 'node' &&
        this.displayedElement &&
        node?.id === this.displayedElement.id;
      return isDisplayed ? 26 : 11;
    },
    // Derives the node's color live -- colorKeyFor already returns the final hex
    // color for Rank/Degree modes, or a key needing pointColorMapCache's lookup
    // for Group/Community (mirroring the native 'map' strategy's own unmapped-key
    // fallback, since a JS callback doesn't get that for free).
    computePointColor(node) {
      if (!node) return this.labelColor('text');
      const key = this.colorKeyFor(node);
      if (key === undefined) return this.labelColor('text');
      if (this.nodeColorMode === 'rank' || this.nodeColorMode === 'degree') return key;
      return this.pointColorMapCache[key] ?? this.labelColor('text');
    },
    // Cached once per render pass (initializeCosmograph()/applyDesign()).
    // Percentile rank (not min-max) by |score| among currently-displayed edges:
    // most surviving edges' p-values commonly underflow to (near) the same
    // tiny value, which under a min-max scale bunches almost everyone at one
    // end -- ranking spreads them across the full width/color range instead.
    // Also sidesteps p_value === 0 producing -log10(0) === Infinity, which
    // would otherwise poison a min-max range for every other edge.
    refreshEdgeScoreRange() {
      if (this.edgeStyleMode === 'unweighted') {
        this.edgeScorePercentiles = [];
        return;
      }
      this.edgeScorePercentiles = computePercentileRanks(
        this.networkEdges.map((edge) => computeEdgeScore(edge, this.edgeStyleMode))
      );
    },
    // Spans a fixed [1, 8]px by percentile rank regardless of mode, rather than
    // clamping the raw score directly as pixels -- effect size (always in
    // [-1, 1]) previously rendered as a near-invisible sliver even at its
    // theoretical max. edgeScorePercentiles is keyed by position in
    // edgesForGraph/networkEdges, which CosmographGraph's `index` matches.
    computeLinkWidth(edge, index) {
      if (!edge) return 2;
      const percentile = this.edgeScorePercentiles[index];
      if (percentile == null) return edge.set === 'external' ? 6 : (edge.width ?? 2);
      return 1 + percentile * 7;
    },
    computeLinkColor(edge, index) {
      if (!edge) return this.labelColor('text');
      const percentile = this.edgeScorePercentiles[index];
      if (percentile == null) return edge.set === 'external' ? 'black' : this.labelColor('text');
      // Effect size is bounded and its sign is directly meaningful (unlike an
      // unbounded p-value) -- a diverging scale on the actual signed value, not
      // percentile rank, so 0 always lands exactly on "least visible" (blended
      // into the background) regardless of what else is currently displayed.
      // Cold (primary blue) for negative, warm (amber) for positive.
      if (this.edgeStyleMode === 'effect') {
        const magnitude = Math.min(Math.abs(edge.effect_size ?? 0), 1);
        const endColor = (edge.effect_size ?? 0) < 0 ? this.labelColor('primary-darken-1') : this.labelColor('warning');
        return interpolateHexColor(this.labelColor('background'), endColor, magnitude);
      }
      // Magnitude only (sign discarded) -- same fixed [0, 1] domain reasoning as
      // 'effect' above, just sequential (light grey to black) instead of diverging,
      // for when only "how strong" matters, not direction.
      if (this.edgeStyleMode === 'effectAbs') {
        const magnitude = Math.min(Math.abs(edge.effect_size ?? 0), 1);
        return interpolateHexColor(this.labelColor('chart-grid'), '#000000', magnitude);
      }
      // Grey scale, same light-grey-to-black endpoints as 'effectAbs' (just driven
      // by percentile rank instead of the raw score, since -log10(p) is unbounded --
      // see computeEdgeScore) -- edges previously reused the node blue, which read
      // as confusingly similar to node coloring.
      return interpolateHexColor(this.labelColor('chart-grid'), '#000000', percentile);
    },
    // Recolors/reweights nodes+edges based on current selection/external/theme
    // state without rebuilding the whole graph (kept lightweight so pan/zoom/
    // camera state isn't reset on every click or theme toggle).
    // Use instead of applyDesign() right after initializeCosmograph(). Its
    // refreshData() upload already carries the full design config (point/link
    // colors, sizes, widths via CosmographGraph's designConfig()), and
    // initializeCosmograph() already refreshed the edge score range and reapplied
    // the selection -- so applyDesign()'s refreshDesign() would only recompute
    // every point/link style a second time (~9 s on a ~500k-edge whole network).
    // Only the state save is left to do.
    finishGraphRebuild(saveState = true) {
      if (saveState) this.saveState();
    },
    async applyDesign(saveState = true) {
      if (!this.$refs.graph) return;

      // Refreshed here (not just initializeCosmograph()) so switching
      // edgeStyleMode via the toolbar dropdown -- which only calls applyDesign(),
      // not a full rebuild -- normalizes against the newly-selected mode's scores.
      this.refreshEdgeScoreRange();

      // Instant, synchronous -- safe to run every time regardless of any
      // in-flight setConfig() below.
      this.reapplySelection();

      await this.$refs.graph.refreshDesign();

      if (saveState) {
        this.saveState();
      }
    },
    // Builds the colorKey -> color lookup computePointColor() consumes for
    // Group/Community modes. Node-type mode: one entry per known group plus a
    // darkened '<group>_external' variant, so a single static object handles
    // both dimensions instead of a per-point function. Community mode has no
    // external variant (whole-network nodes are never external) and delegates
    // to buildCommunityColorMap() instead -- see there for why it can't reuse
    // colorForGroup's hash. Only called for those two modes (see
    // refreshNodeColorState) -- Rank/Degree modes' colorKey is already the
    // final hex color (see colorKeyFor/rankColorFor/degreeColorFor), no lookup
    // map needed.
    buildPointColorMap() {
      if (this.nodeColorMode === 'community') return this.buildCommunityColorMap();
      const colorMap = {};
      const groupColors = assignGroupColors(this.legendGroups);
      for (const key of this.includedNodeTypes) {
        const color = groupColors[key];
        colorMap[key] = color;
        colorMap[`${key}_external`] = darkenHexColor(color, 0.35);
      }
      return colorMap;
    },
    // node_group/source_table is fully user-defined on the backend, not a fixed
    // set of categories -- colors are assigned by index over legendGroups (the
    // sorted set of groups actually present), using the fixed validated palette
    // for the first few slots so a handful of groups stay maximally distinct; see
    // assignGroupColors.
    colorForGroup(key) {
      return assignGroupColors(this.legendGroups)[key];
    },
    // Node-type color for a single node -- used by the Details panel's Group chip.
    // Unlike colorForGroup/legendGroups (which switch to community ids while
    // clustering is active, since the legend itself switches to showing
    // communities then), this always keys off source_table, so the Group chip
    // keeps showing -- and coloring -- the node's actual type regardless of
    // clustering mode, matching NodeRankingTable's own Group column.
    colorForNodeGroup(node) {
      const key = node?.source_table ? node.source_table.split('_').pop() : undefined;
      if (!key) return undefined;
      const keys = this.sortLegendKeys(
        [...new Set(this.graphNodes.map((n) => (n.source_table ? n.source_table.split('_').pop() : undefined)).filter(Boolean))]
      );
      return assignGroupColors(keys)[key];
    },
    // Shared comparator for legend/community keys: numeric keys sort by value
    // (so "2" comes before "14"), non-numeric keys (e.g. 'Unassigned') sort last
    // alphabetically. Used both for legend display order and community color
    // assignment, so the two stay consistent.
    sortLegendKeys(keys) {
      return keys.sort((a, b) => {
        const na = Number(a);
        const nb = Number(b);
        const aIsNum = !Number.isNaN(na);
        const bIsNum = !Number.isNaN(nb);
        if (aIsNum && bIsNum) return na - nb;
        if (aIsNum) return -1;
        if (bIsNum) return 1;
        return a.localeCompare(b);
      });
    },
    // Community ids are short, similar-looking strings ("0", "1", "2", ...) that
    // generateGroupColor's per-character hash can't spread apart (their hues
    // land within a few degrees of each other). interpolateRainbow sampled
    // evenly across however many communities are actually present guarantees
    // distinct colors regardless of what the ids look like. Sorted numerically
    // first (falling back to string order for the 'Unassigned' bucket) purely
    // so the same community gets a stable color across re-renders at the same
    // resolution.
    buildCommunityColorMap() {
      const sortedKeys = this.sortLegendKeys(Array.from(this.includedNodeTypes));
      const count = sortedKeys.length;
      const colorMap = {};
      sortedKeys.forEach((key, index) => {
        colorMap[key] = interpolateRainbow(count > 1 ? index / count : 0);
      });
      return colorMap;
    },
    // Legend dot / exported-PNG legend color -- single-key lookup wrapper around
    // whichever map (node-type or community) is currently in play.
    colorForLegendKey(key) {
      if (this.nodeColorMode === 'community') return this.buildCommunityColorMap()[key] ?? this.labelColor('text');
      return this.colorForGroup(key);
    },
    // GraphToolbar's switches are v-model'd through props/events rather than a
    // direct v-model on physics_on/hideUnconnected (the toolbar no longer owns
    // that state). CosmographGraph watches its own physicsOn prop, so no
    // explicit pause()/unpause() call is needed here.
    onPhysicsChange(value) {
      this.physics_on = value;
    },
    // graphNodes' membership changes, so the graph needs a full data refresh
    // (which sets up includedNodeTypes fresh) rather than a targeted patch.
    async onHideUnconnectedChange(value) {
      this.hideUnconnected = value;
      await this.initializeCosmograph();
      this.finishGraphRebuild();
    },
    // Unlike hideUnconnected (which changes which points are even uploaded),
    // node color is now computed live per point (pointColorByFn), so switching
    // modes just needs fresh state (refreshNodeColorState) and a lightweight
    // applyDesign() refresh -- same reasoning as onEdgeStyleModeChange below.
    onNodeColorModeChange(value) {
      this.nodeColorMode = value;
      this.refreshNodeColorState();
      this.applyDesign();
    },
    // Unlike node coloring, linkWidthByFn/linkColorByFn already read live
    // edgeStyleMode state per edge on every call, so no data rebuild is needed.
    onEdgeStyleModeChange(value) {
      this.edgeStyleMode = value;
      this.applyDesign();
    },
    // Toolbar mode toggle: only one of rect/polygon selection can be active at a
    // time (or neither, for plain zoom/pan) -- always deactivate both first so
    // switching modes (or back to "zoom") doesn't leave a stale one still armed.
    applySelectionMode() {
      if (!this.$refs.graph) return;
      if (this.selectionMode === 'rect' || this.selectionMode === 'polygon') {
        // activateRectSelection()/activatePolygonSelection() already deactivate
        // whichever tool was previously active and clear any leftover
        // point-selection constraint before arming themselves -- see
        // reapplySelection() for why leaving one active would scope every
        // subsequent drag down to it.
        if (this.selectionMode === 'rect') {
          this.$refs.graph.applyRectSelection();
        } else {
          this.$refs.graph.applyPolygonSelection();
        }
      } else {
        this.$refs.graph.deactivateSelectionTools();
        // Back to zoom/pan: reassert the real selectedNetworkNodes/displayed-node
        // highlight, which reapplySelection() skipped touching while a selection
        // tool was active.
        this.reapplySelection();
      }
    },
    // Adds whatever a rect/polygon drag just picked out to selectedNetworkNodes
    // (additive, like double-click -- doesn't clear any prior selection), then
    // runs it through the normal pipeline so it's reflected in the Selection
    // panel and persists past the next click instead of just flashing briefly.
    handleAreaSelected(pointIndices) {
      if (!pointIndices || !pointIndices.length) return;
      const newNodes = pointIndices
        .map((index) => this.networkNodes.find((n) => n.id === this.$refs.graph?.getPointId(index)))
        .filter((node) => node && !this.isNodeInNetworkSelected(node));
      if (!newNodes.length) return;
      this.selectedNetworkNodes.push(...newNodes);
      this.checkSelectAll();
      this.applyDesign();
    },
    // Field resets shared by clearNetwork() and updateData()'s context switch --
    // split out so a caller that's about to immediately load a different, known
    // network (updateData() when a saved state exists for the new context) can
    // reset these without also driving a Cosmograph render of the empty state in
    // between (see updateData()).
    resetNetworkFields() {
      this.clusteringActive = false;
      this.nodeColorMode = 'group';
      this.edgeStyleMode = 'unweighted';
      this.lastNetworkMode = null;
      this.appliedNetworkSettings = null;
      this.networkNodes = [];
      this.networkEdges = [];
      this.displayedNodes = null;
      this.displayedEdges = null;
      this.allInternalEdges = [];
      this.allExternalEdges = [];
      this.displayedElement = null;
      this.displayedElementType = null;
      this.isDetailsNodeSelected = false;
      this.selectedNetworkNodes = [];
      this.recentNeighborNodeIds = [];
      this.neighborsSubTab = null;
    },
    async clearNetwork(full = true, saveState=true){
      this.pushUndoSnapshot();
      this.clearNetworkWarn = false;
      this.resetNetworkFields();
      if(full){
        // initializeCosmograph() is awaited and no separate refreshDesign() follows
        // any more (see finishGraphRebuild()), so nothing from this clear can still
        // be applying colors to the emptied network once loadState() (called right
        // after by updateData()'s context switch) uploads its data.
        await this.initializeCosmograph();
        this.finishGraphRebuild(saveState);
      } else{
        await this.sendToNetwork()
      }
    },
    async clearUnselectedNodes(){
      this.pushUndoSnapshot();
      this.clearNetworkWarn = false;
      // Pruning down to the selection changes the graph out from under
      // lastNetworkMode -- see setNetworkNodes() for why this must be reset.
      this.lastNetworkMode = null;
      // Set to only selected Nodes
      this.networkNodes =  [...this.selectedNetworkNodes];
      // filter edges now
      this.filterForNetworkEdges();
      // override internal edges with filtered edges
      this.allInternalEdges = this.networkEdges;
      await this.initializeCosmograph();
      this.checkSelectAll();
      this.finishGraphRebuild(true);
    },
    async saveNetworkImage() {
      await this.captureImage();
      if (this.imageUrl) {
        this.$refs.downloadLink.click();
      } else {
        console.error("Image URL is not available yet");
      }
    },
    async captureImage() {
      this.imageUrl = await this.$refs.graph?.captureImage((ctx, canvas) => {
        // Legend entries: whatever groups are actually present, same as the on-screen legend
        drawLegendPanel(ctx, canvas, this.legendItems, {
          textColor: this.labelColor('text'),
          panelColor: this.labelColor('surface-bright'),
          borderColor: this.labelColor('surface-variant'),
        }, this.legendTitle);
      });
    },


    // Advanced Settings methods
    // Only stores the new values -- nothing is refetched here. Settings take
    // effect on the next "Send Selected Nodes" / "Send Whole Network" click (or
    // Connect Nodes action), never while the user is still typing. The Network
    // Overview panel shows the settings the displayed network was actually built
    // with (appliedNetworkSettings) and flags when these inputs have diverged.
    addSettings(data) {
      Object.entries(data).forEach(([key, value]) => {
        if (key in this) {
          this[key] = value; // Update the corresponding variable in the parent
        } else {
          console.warn(`Unhandled key: ${key}`);
        }
      });
    },
    // Whole Network Settings methods -- same "store only, apply on click" rule.
    updateWholeNetworkSettings(data) {
      Object.entries(data).forEach(([key, value]) => {
        if (key in this) {
          this[key] = value;
        } else {
          console.warn(`Unhandled key: ${key}`);
        }
      });
    },
    // The settings currently entered in the panel for the given mode -- what a
    // request made right now would use. Stored as appliedNetworkSettings when a
    // request actually succeeds.
    snapshotNetworkSettings(mode) {
      if (mode === 'whole') {
        return {
          mode,
          testType: this.wholeNetworkTests.testType,
          correction: this.wholeNetworkTests.correction,
          density: this.density,
        };
      }
      return {
        mode: 'nodes',
        testType: this.selectedTests.testType,
        correction: this.selectedTests.correction,
        signThresh: this.signThresh,
        topNodesNumber: this.topNodesNumber,
        topPerNodeCount: this.topPerNodeCount,
      };
    },
    // Settings a Connect Nodes request uses. A selected-nodes network's settings
    // are fixed once it's built (by Send Selected Nodes, or by the first Connect
    // Nodes on a whole network) -- edits in the Network Statistics Configuration
    // only take effect on the next "Send Selected Nodes". Anything else (whole
    // network / nothing recorded) takes the panel's current values.
    connectSettings() {
      return this.appliedNetworkSettings?.mode === 'nodes'
        ? this.appliedNetworkSettings
        : this.snapshotNetworkSettings('nodes');
    },
    // Called after a successful Connect Nodes fetch, before its result is merged
    // in. Connecting from a whole network turns it into a selected-nodes network:
    // only the selected nodes are kept (all whole-network edges dropped), the
    // fetch result is added onto them, and the settings it used become the
    // network's fixed settings. Within a selected-nodes network results append.
    startConnectFetch(settings) {
      if (this.appliedNetworkSettings?.mode === 'whole') this.keepOnlySelectedNodes();
      this.appliedNetworkSettings = settings;
    },
    keepOnlySelectedNodes() {
      const keepIds = new Set(this.selectedNetworkNodes.map((node) => node.id));
      this.networkNodes = this.networkNodes.filter((node) => keepIds.has(node.id));
      this.allInternalEdges = [];
      this.allExternalEdges = [];
      this.networkEdges = [];
      // Communities/annotations belonged to the whole network being discarded.
      this.clusteringActive = false;
      if (this.nodeColorMode === 'community') this.nodeColorMode = 'group';
      this.resetCommunityAnnotation();
      this.resetScoreClustering();
    },

    // Context methods
    async updateData(val) {
      //console.log("updateData val ", val)
      this.contextValue = val ? val.value : null;
      const context = await this.getContexts(this.contextValue);
      this.searchText = "";
      this.selectedNodes = [];
      this.isReadOnly = false;
      this.dropdownNodes= [];
      // getCosmograph/getLeidenMetagraph scope the whole network to whatever
      // context is currently selected, so a graph fetched under the old
      // context (or no context) is stale for the new one -- don't leave
      // lastNetworkMode pointing at it. User re-runs "Send Whole Network" /
      // "Run Leiden Clustering" to load it for the newly selected context.
      this.lastNetworkMode = null;
      if (context) {
        console.log("context.content.contextName",context.content.contextName)
        console.log("context.content.tests",context.content.tests)
        this.selectedTests = {
          testType: context.content.testType ?? 'parametric',
          correction: context.content.correction ?? 'bh',
        };
        this.wholeNetworkTests = {
          testType: context.content.testType ?? 'parametric',
          correction: context.content.correction ?? 'bh',
        };
        this.disableSelections = true;
      }
      else{
        this.selectedTests = { testType: 'parametric', correction: this.staticCorrection };
        this.wholeNetworkTests = { testType: 'parametric', correction: this.staticCorrection };
        this.disableSelections = false;
      }
      // clearNetwork(true, ...) drives a full Cosmograph render of the emptied-out
      // network -- necessary so the old context's graph doesn't linger on screen
      // when the new context has nothing saved yet. But when a saved state DOES
      // exist for the new context, loadState() below is about to immediately
      // upload that instead, making clearNetwork()'s render a wasted upload of an
      // empty points array -- which Cosmograph's data layer logs as "Failed to
      // upload points data: The data is invalid or empty." Skip straight to the
      // field resets (no Cosmograph render) in that case and let loadState() do
      // the one real upload.
      if (loadNetworkState(this.contextValue)) {
        this.resetNetworkFields();
      } else {
        await this.clearNetwork(true, false);
      }
      await this.loadState();
      // Undo snapshots hold node/edge data scoped to whatever context was active
      // when they were pushed (clearNetwork() above just pushed one for the
      // context/network being switched away from). Carrying them across a context
      // switch would let undo restore a different context's -- or the static
      // network's -- data into the one now selected, so the history doesn't
      // carry over.
      this.undoStack = [];
    },
    // Real multiple-testing correction used to precompute the static network's
    // edges (the UI can't meaningfully offer a different one -- see
    // readOnlyCorrection on AdvancedSettings/StatisticalTestLine).
    async fetchNetworkConfig() {
      try {
        const response = await fetch(`${BASE_URL}/general/api/networkConfig/`, {
          method: 'GET',
          headers: {
            'Content-Type': 'application/json',
            'X-CSRFToken': getCookie('csrftoken'),
          },
          credentials: 'include',
        });
        const data = await response.json();
        if (data?.correction) this.staticCorrection = data.correction;
      } catch (error) {
        console.warn('Could not fetch network config, defaulting correction to bh:', error);
      }
    },
    async getContexts(val) {
      if(val){
        try {
          const wantedFields = ['contextValue', 'content']
          let url = new URL(`${BASE_URL}/context/api/retrieveContexts/`);
          url.search = new URLSearchParams({fields: wantedFields});
          const response = await fetch(url, {
            method: 'GET',
            headers: {
              'Content-Type': 'application/json',
              'X-CSRFToken': getCookie("csrftoken")
            },
            credentials: 'include',
          });
          const data = await response.json();

          const context = data.result.filter(item => item.contextValue === val)[0];
          this.imageText = context.content.contextName.replace(/\s+/g, '-');

          return context;  // Return the first matched item directly
        } catch (error) {
          console.error('Error:', error);
          this.infoText = "Could not load the selected study's details.";
          this.infoType = "error";
          this.showInfo = true;
          return null;  // Return null in case of error
        }
      }
      return null;  // Return null if contextVal/ val = null
    },

    // Page/ State Reload
    // Fields that describe "how the network is being viewed" as opposed to the
    // network data itself -- shared by saveState() (localStorage persistence),
    // pushUndoSnapshot() and undo() so the field list only lives in one place.
    buildUserSettings() {
      return {
        selectedNodes: this.selectedNodes,
        selectedNetworkNodes: this.selectedNetworkNodes,
        selectedTests: this.selectedTests,
        signThresh: this.signThresh,
        fixThreshold: this.fixThreshold,
        topNodesNumber: this.topNodesNumber,
        topPerNodeCount: this.topPerNodeCount,
        selectAll: this.selectAll,
        wholeNetworkTests: this.wholeNetworkTests,
        density: this.density,
        lastNetworkMode: this.lastNetworkMode,
        appliedNetworkSettings: this.appliedNetworkSettings,
        nodeColorMode: this.nodeColorMode,
        edgeStyleMode: this.edgeStyleMode,
        // Community detection -- persisted so the legend still shows "Communities
        // (Infomap)" etc. (and the modularity/conductance readout still works)
        // after a localStorage reload, instead of silently reverting to node-type
        // colors. The nodes themselves already carry their community_rX fields.
        clusteringActive: this.clusteringActive,
        clusteringAlgorithm: this.clusteringAlgorithm,
        selectedAlgorithm: this.selectedAlgorithm,
        leidenResolution: this.leidenResolution,
        leidenMeta: this.leidenMeta,
        // Community Annotation -- only the runId/startedAt pointer is persisted, not the
        // (potentially large) result payload itself, so a reload can reconnect to a run
        // still in progress server-side rather than losing track of it entirely.
        communityAnnotationRunId: this.communityAnnotationRunId,
        communityAnnotationStartedAt: this.communityAnnotationStartedAt,
        // Score Clustering -- same runId/startedAt-only persistence reasoning as Community
        // Annotation above.
        scoreClusteringRunId: this.scoreClusteringRunId,
        scoreClusteringStartedAt: this.scoreClusteringStartedAt,
      };
    },
    restoreUserSettings(user_settings) {
      this.selectedNodes = user_settings.selectedNodes;
      this.selectAll = user_settings.selectAll;
      this.updateSearchText();

      this.selectedNetworkNodes = user_settings.selectedNetworkNodes;
      const loaded = user_settings.selectedTests;
      this.selectedTests = (loaded?.testType !== undefined)
        ? loaded
        : { testType: 'parametric', correction: loaded?.correction ?? 'bh' };
      this.signThresh = parseFloat(user_settings.signThresh);
      this.fixThreshold = user_settings.fixThreshold;
      this.topNodesNumber = parseInt(user_settings.topNodesNumber);
      this.topPerNodeCount = user_settings.topPerNodeCount;
      this.wholeNetworkTests = user_settings.wholeNetworkTests ?? { testType: 'parametric', correction: 'bh' };
      this.density = user_settings.density !== undefined ? parseFloat(user_settings.density) : 0.01;
      this.lastNetworkMode = user_settings.lastNetworkMode ?? null;
      // Older saved states predate appliedNetworkSettings -- best effort: if they
      // recorded which button built the network, assume the saved inputs were
      // the ones applied (true back then, since every input change refetched).
      this.appliedNetworkSettings = user_settings.appliedNetworkSettings
        ?? (this.lastNetworkMode ? this.snapshotNetworkSettings(this.lastNetworkMode) : null);
      // Community detection -- older saved states won't have these fields, so
      // fall back to "no clustering" rather than showing a legend title for
      // data that isn't actually there.
      this.clusteringActive = user_settings.clusteringActive ?? false;
      this.clusteringAlgorithm = user_settings.clusteringAlgorithm ?? null;
      // Guard against a stale 'community' mode with no actual community data
      // (older saved states won't have nodeColorMode at all either).
      this.nodeColorMode = (user_settings.nodeColorMode === 'community' && !this.clusteringActive)
        ? 'group'
        : (user_settings.nodeColorMode ?? 'group');
      this.edgeStyleMode = user_settings.edgeStyleMode ?? 'unweighted';
      this.selectedAlgorithm = user_settings.selectedAlgorithm ?? 'leiden';
      this.leidenResolution = user_settings.leidenResolution ?? 1.0;
      this.leidenMeta = user_settings.leidenMeta ?? {};
      this.communityAnnotationRunId = user_settings.communityAnnotationRunId ?? null;
      this.communityAnnotationStartedAt = user_settings.communityAnnotationStartedAt ?? null;
      this.scoreClusteringRunId = user_settings.scoreClusteringRunId ?? null;
      this.scoreClusteringStartedAt = user_settings.scoreClusteringStartedAt ?? null;
    },
    saveState() {
      // Named-context saves are disabled: several contexts' full nodes/edges accumulating
      // under their own context_* keys routinely pushed total localStorage usage over the
      // browser's per-origin quota, throwing out of unrelated actions (e.g. community
      // annotation status updates). "Resume this context's network view on reload" is lost
      // for now, until this moves to a store with real headroom (e.g. IndexedDB).
      // staticNetwork (no context selected) is still saved -- if a static network large
      // enough to exceed quota on its own is written, saveNetworkState() catches that
      // failure rather than throwing, same safety net as before.
      if (this.contextValue) return;
      const exportData = { nodes: this.networkNodes, edges: this.networkEdges,
        vis_options: {simulation: {enabled: this.physics_on}}, user_settings: this.buildUserSettings() };
      saveNetworkState(this.contextValue, exportData);
    },
    async loadState() {
      const savedState = loadNetworkState(this.contextValue);
      if (savedState) {
        console.log("Load State savedState", savedState)
        const { nodes, edges, vis_options, user_settings } = savedState;
        this.networkNodes = nodes;
        // Guard against a stale/edited saved state where an edge references a node id
        // no longer present: initializeCosmograph() looks up each edge endpoint's point
        // index by id, and an edge with no matching node produces an undefined
        // sourceIndex/targetIndex that crashes the Cosmograph rebuild entirely.
        // filterForNetworkEdges() isn't usable here since it rebuilds from
        // allInternalEdges/allExternalEdges, which aren't part of the persisted state.
        const nodeIds = new Set(nodes.map((node) => node.id));
        this.networkEdges = edges.filter((edge) => nodeIds.has(edge.from) && nodeIds.has(edge.to));
        // allInternalEdges isn't itself persisted (see above), but it's the array
        // filterForNetworkEdges() actually derives edges from -- leaving it at its
        // default [] here means any later call to filterForNetworkEdges() (e.g. from
        // undo(), or the Connect Nodes flow) would wipe every edge just restored above.
        this.allInternalEdges = this.networkEdges;
        // vis_options.physics is the pre-Cosmograph-migration shape; fall back to it
        // so localStorage state saved before this change still loads correctly.
        this.physics_on = vis_options?.simulation?.enabled ?? vis_options?.physics?.enabled ?? true;

        this.restoreUserSettings(user_settings);
        await this.initializeCosmograph(); // Reapply the state to the new network
        this.finishGraphRebuild(false);
        this.resumeCommunityAnnotationIfNeeded();
        this.resumeScoreClusteringIfNeeded();
      }
    },
    // Undo: called at the start of every network-changing action (see the call
    // sites in sendToNetwork/sendWholeNetwork/runLeidenClustering/clearNetwork/
    // clearUnselectedNodes/fetchNodesAndEdges/fetchNodeGroupEdges), right before
    // that action actually mutates networkNodes/allInternalEdges. Deliberately a
    // full clone rather than a diff of what changed -- a diff can only express
    // "what this one action changed", which falls apart once several actions
    // have layered on top of each other (e.g. clearing a network built up via
    // several individual "Connect Node" clicks: undoing just the last connect
    // wouldn't bring back the nodes added by the connects before it). A full
    // snapshot is always correct to restore regardless of how the state was
    // built up, at the cost of the clone itself -- capped at 3 entries to keep
    // that cost bounded even for large networks.
    pushUndoSnapshot() {
      // Undo is disabled for now (see UNDO_ENABLED) -- skip the full network
      // clone, which is the expensive part on large networks.
      if (!UNDO_ENABLED) return;
      // structuredClone can't handle Vue's reactive Proxy-wrapped arrays/objects
      // (this.networkNodes, this.allInternalEdges, buildUserSettings() are all
      // reactive) -- it throws "Proxy object could not be cloned" regardless of
      // what the proxy wraps. JSON round-tripping sidesteps that, and is safe
      // here since this is the same plain-JSON-serializable data saveState()
      // already round-trips through localStorage.
      this.undoStack.push({
        nodes: JSON.parse(JSON.stringify(this.networkNodes)),
        // allInternalEdges is the source networkEdges is filtered from
        // (see filterForNetworkEdges()); allExternalEdges is always empty
        // (the platform doesn't support external nodes), so it's not snapshotted.
        internalEdges: JSON.parse(JSON.stringify(this.allInternalEdges)),
        settings: JSON.parse(JSON.stringify(this.buildUserSettings())),
      });
      if (this.undoStack.length > 3) this.undoStack.shift();
    },
    async undo() {
      const snapshot = this.undoStack.pop();
      if (!snapshot) return;
      this.networkNodes = snapshot.nodes;
      this.allInternalEdges = snapshot.internalEdges;
      this.filterForNetworkEdges();
      this.restoreUserSettings(snapshot.settings);
      await this.initializeCosmograph();
      this.finishGraphRebuild();
    },
  },
  watch: {
    // Clears the header "Tables" highlight once the user actually switches
    // over there -- see notifyTablesContentProduced().
    visualizationTab(value) {
      if (value === 'tables') this.tablesTabHighlighted = false;
    },
    // Same, but for a Tables sub-tab's own highlight once it becomes active.
    tablesActiveTab(value) {
      if (Object.prototype.hasOwnProperty.call(this.tableSubtabHighlights, value)) {
        this.tableSubtabHighlights[value] = false;
      }
    },
    // Keeps "Full Network Statistics" in sync with whichever context is
    // selected, independent of whether/when a network is sent to the graph.
    // immediate: true covers the initial load, including a context restored
    // by loadState() in mounted() (which sets contextValue directly, not via
    // updateData()).
    contextValue: {
      immediate: true,
      handler() {
        this.fetchFullNetworkStatistics();
      },
    },
    // Get the full network networks test type if it's not already fixed (in caase of a selected context) 
    fullNetworkStatsTestType() {
      if (this.contextValue == null) this.fetchFullNetworkStatistics();
    },
    // Unlike testType above, threshold isn't overridden by a selected context (it's always
    // applied server-side, see GetCosmographView/get_whole_network_new), so this always
    // refetches. Debounced -- see fullNetworkStatsThresholdDebounce -- since this is a
    // free-typed number field and each fetch is a full significance scan server-side.
    fullNetworkStatsThreshold() {
      if (this.fullNetworkStatsThresholdDebounce) clearTimeout(this.fullNetworkStatsThresholdDebounce);
      this.fullNetworkStatsThresholdDebounce = setTimeout(() => {
        this.fullNetworkStatsThresholdDebounce = null;
        this.fetchFullNetworkStatistics();
      }, 600);
    },
    showDropdown(newVal) {
      // Add or remove the global click listener when dropdown visibility changes
      if (newVal) {
        document.addEventListener('click', this.handleClickOutside);
        this.activeIndex = -1;
      } else {
        document.removeEventListener('click', this.handleClickOutside);
      }
    },
    '$vuetify.theme.global.name'(newTheme, oldTheme) {
      console.log(`Theme changed from ${oldTheme} to ${newTheme}`);
      this.applyDesign(false); // Trigger the network update
    },
    // Keeps the "Node type to score" select pointed at a node type that's actually present --
    // defaults it once node types become known, and re-defaults if the previously-selected one
    // disappears (e.g. after re-clustering a different network).
    scoreClusteringNodeGroups: {
      immediate: true,
      handler(groups) {
        if (!groups.includes(this.scoreClusteringNodeGroup)) {
          this.scoreClusteringNodeGroup = groups[0] ?? null;
        }
      },
    },
    // Switching between Gene/Disease invalidates the previously-selected id scheme (they're
    // disjoint option lists) -- reset to that category's first scheme.
    scoreClusteringType() {
      this.scoreClusteringTarId = this.scoreClusteringTarIdOptions[0]?.value ?? null;
    },
    // fetchNetworkConfig() is async and may resolve after updateData() already ran
    // with the 'bh' fallback -- re-sync selectedTests.correction once the real
    // value arrives, but only if still in static (no-context) mode.
    staticCorrection(newVal) {
      if (this.contextValue == null) {
        this.selectedTests = { ...this.selectedTests, correction: newVal };
      }
    },
    // No watcher on leidenResolution anymore: since buildLeidenUrl now only requests the one
    // entered resolution (see there), editing the input has nothing loaded yet to recolor
    // with -- the user has to click "Run"/"Re-run Clustering" to actually fetch and apply a
    // different resolution, same as changing the algorithm. runLeidenClustering() already
    // resets Community Annotation/Score Clustering at the start of every run, so that's still
    // covered.
    // The selection changed, so any previously-fetched enrichment/label results no longer
    // match -- clear all three node-set-scoped tabs (g:Profiler, Reactome, Gemini) rather than
    // showing stale results computed on a different node set next to freshly-run ones with no
    // way to tell them apart. Community Annotation is deliberately not included here -- it's
    // scoped to all communities, not the current selection, so it isn't invalidated by this.
    selectedNetworkNodes: {
      deep: true,
      handler() {
        this.enrichmentResults = [];
        this.enrichmentRan = false;
        this.reactomeEnrichmentResults = [];
        this.reactomeEnrichmentRan = false;
        this.reactomeUnmappedMetabolites = [];
        this.geminiLabel = null;
      },
    },
    },
    beforeUnmount() {
      // Clean up event listener when component is destroyed
      document.removeEventListener('click', this.handleClickOutside);
      if (this._clickTimer) {
        clearTimeout(this._clickTimer);
        this._clickTimer = null;
      }
      // CosmographGraph tears down its own Cosmograph instance in its own
      // beforeUnmount hook -- no explicit destroy() call needed here.
      // Only stops this tab's local polling loop -- the Celery task/DIGEST job itself keeps
      // running server-side, and its runId (already persisted via saveState) is what lets a
      // later reload reconnect to it instead of losing track of it.
      clearTimeout(this.communityAnnotationPollTimer);
      clearTimeout(this.scoreClusteringPollTimer);
    },

  mounted() {
    const theme = useTheme();
    // One-shot declutter: saveState() no longer writes named-context graph dumps (see
    // saveState()), but browsers that already have old ones sitting in localStorage from
    // before this change keep counting them against the shared per-origin quota -- this
    // clears them out so they stop crowding out staticNetwork and the differential-network
    // comparison state, both of which this leaves untouched.
    clearStaleNetworkContextState();
    this.loadState(); // Load state when the component is mounted
    this.fetchNetworkConfig(); // Real correction used for the static network (see watch)
    this.selectedBorderColor = theme.current.value.colors['primary']; // Correct way to access the primary color
    // @cosmos.gl/graph wires up d3-zoom internally, which attaches its own native
    // dblclick.zoom handler (zoom in centered on the cursor) directly to the canvas
    // by default -- there's no public config to turn it off, and it fires on every
    // double-click (node or background), overriding centerOnPoint()'s result right
    // after it runs. A capture-phase listener added directly on the canvas doesn't
    // help here: for listeners on the *same* element, the capture flag doesn't
    // determine order, registration order does -- and d3-zoom's listener is already
    // attached by the time ours would be, so it always runs first regardless. Doing
    // this on `network` instead (an ancestor of the canvas, and stable across
    // Cosmograph instance rebuilds, unlike the canvas itself) means the capture
    // phase genuinely reaches this listener before the event ever reaches the
    // canvas, so stopPropagation() here keeps it from reaching d3-zoom at all. Our
    // own double-click detection is built from two onPointClick calls within
    // 280ms, not the native dblclick DOM event, so it's unaffected.
    this.$refs.network?.addEventListener('dblclick', (e) => e.stopPropagation(), true);
  },
};
</script>

<style scoped>

/* GraphToolbar's content box is a fixed ~48px (density="compact") with
   overflow:hidden -- the default compact v-select field height (40px) plus
   its outlined-variant floating label leaves too little clearance and pokes
   into the network view sitting directly above with no gap. Shrinking the
   field via this CSS var (read by Vuetify's own field height calc), plus the
   outlined variant's own reserved label-notch padding below it, keeps it
   comfortably inside the toolbar instead. */
.toolbar-select :deep(.v-field) {
  --v-input-control-height: 26px;
  --v-field-padding-bottom: 2px;
  font-size: 0.72rem;
}
.toolbar-select :deep(.v-field__input) {
  min-height: 26px;
  padding-top: 0;
}
.toolbar-select :deep(.v-label) {
  font-size: 0.72rem;
}
.toolbar-select :deep(.v-select__selection-text) {
  font-size: 0.72rem;
}

.network-page {
  min-height: calc(100vh - 220px);
}

.hero {
  padding: 2rem;
  border-radius: 4px;
  background: linear-gradient(135deg, rgba(25, 118, 210, 0.12), rgba(17, 24, 39, 0.04));
  border: 1px solid rgba(25, 118, 210, 0.16);
}

.eyebrow {
  margin: 0 0 0.5rem;
  text-transform: uppercase;
  letter-spacing: 0.14em;
  font-size: 0.78rem;
  font-weight: 700;
  color: rgb(var(--v-theme-primary-darken-1));
}

.title {
  margin: 0;
  font-size: 2.5rem;
  line-height: 1.05;
}

.subtitle {
  margin-top: 0.9rem;
  max-width: 720px;
  font-size: 1.02rem;
  opacity: 0.82;
}

@media (max-width: 1919px) {
  .responsive-card {
    width: 95%;
  }
}

/* .legend-item/.legend-color/etc. now live in NetworkLegend.vue's own scoped
   styles; only the positioning of the legend within this page's graph area
   stays here, since that differs per page. */
.legend {
  position: absolute;  /* Position relative to the nearest positioned ancestor (network container) */
  bottom: 60px;  /* Shifted further into the graph so it doesn't hug the corner */
  left: 40px;    /* Shifted further into the graph so it doesn't hug the corner */
  background: transparent;  /* Transparent background */
  z-index: 10;  /* Ensure it appears above other elements */
  max-height: 400px;  /* Leaves room within the 550px network div for top/bottom offsets */
  overflow-y: auto;   /* Scroll instead of overflowing the graph when there are many communities */
  padding-right: 8px; /* Keep the scrollbar clear of the legend text */
}
.edge-legend {
  position: absolute;  /* Same convention as .legend, opposite corner so the two
                           don't overlap when both a node and edge gradient show at once. */
  bottom: 100px;  /* Cleared above Cosmograph's own bottom-right attribution link,
                      which .legend's bottom-left corner never had to share with. */
  right: 40px;
  z-index: 10;
}
.scrollable-panels {
  max-height: 625px;  /* You can adjust the height as needed */
  overflow-y: auto;   /* This will make the content scrollable */
}
.selected-nodes-scroll {
  max-height: 240px;  /* Keeps the Selection panel a fixed size regardless of how many
                          nodes are selected, instead of growing unbounded. */
  overflow-y: auto;
}

/* Style for the network container */
#network {
  position: relative;  /* Make this container the reference for absolute positioning */
}

</style>