# Graph Report - Gitmatica-merge  (2026-11-22)

## Corpus Check
- cluster-only mode — file stats not available

## Summary
- 4981 nodes · 19675 edges · 137 communities (88 shown, 49 thin omitted)
- Extraction: 90% EXTRACTED · 10% INFERRED · 0% AMBIGUOUS · INFERRED: 1999 edges (avg confidence: 0.85)
- Token cost: 42,738 input · 32,908 output

## Graph Freshness
- Built from commit: `f282137e`
- Run `git rev-parse HEAD` and compare to check if the graph is stale.
- Run `graphify update .` after code changes (no API cost).

## Community Hubs (Navigation)
- BlockPos
- ioexception
- Selection
- GitServices
- LvcTrackingOverlayService.java
- ApplyService.java
- list
- RepoService
- javax.annotation.Nullable
- ModConfig
- .assertEquals
- net.minecraft.core.BlockPos
- org.junit.jupiter.api.Test
- LvcSemanticRepository
- GuiLvcChangeViewer
- path
- LvcTrackingOverlayService
- LvcChunk
- LvcIntPosition
- GuiLvcProjectController
- net.minecraft.client.Minecraft
- GuiLvcProjectManager
- WidgetLvcSearchableListDropdown
- LvcRemoteServerApplyTask
- .placementAt
- LvcCaptureSession
- net.minecraft.client.input.MouseButtonEvent
- LvcOperationHandle
- VerifierInventoryPreview
- Site
- net.minecraft.world.level.Level
- Operation
- net.minecraft.server.level.ServerLevel
- org.spongepowered.asm.mixin.Unique
- org.spongepowered.asm.mixin.injection.Inject
- LvcSemanticDiscardTask
- LvcChangeEntry
- Region
- WidgetLvcBranchDropdown
- .show
- VerifierInventoryOverlay.java
- GuiLvcWarningConfirmDialog
- LvcSemanticRestoreEngine
- LvcSemanticCheckoutTask
- LvcVerifierHiddenMismatchIntegrationTest.java
- LvcHashIndexCodec
- .showTaskError
- WidgetLvcCommitMetadataPanel
- VerifierInventoryOverlay
- Quadrant
- WidgetLvcBlockPosEditor
- GuiLvcProjectEditor
- WidgetLvcProjectRepositoryBrowser
- WidgetLvcCommitHistoryList
- net.minecraft.world.item.ItemStack
- MixinOverlayRenderer.java
- .debug
- LvcSemanticInitProjectTask
- LvcOperationJournal
- LvcProjectSelectionStorage
- .run
- MixinGuiRendererVerifierInventory.java
- GuiLvcProjectBrowser
- LvcSemanticOverlayTask
- LvcProjectCatalog
- net.minecraft.world.level.ChunkPos
- LvcSemanticExportTask
- fi.dy.masa.litematica.schematic.verifier.SchematicVerifier.BlockMismatch
- net.minecraft.world.level.block.state.BlockState
- Mode
- fi.dy.masa.malilib.render.GuiContext
- GitmaticaIcons
- .assertTrue
- ButtonType
- org.spongepowered.asm.mixin.Mixin
- ClientSchematicShadowSync
- Reason
- LvcSiteWorkPlan
- WidgetLvcProjectSubRegion
- LvcOperationRecoveryIntegrationTest
- .info
- .trackingOverlayKey
- MixinChunkRendererSchematicVbo.java
- LvcSitePlacement
- .init
- net.minecraft.nbt.CompoundTag
- GuiLvcConfigs
- Override
- LvcTrackingOverlayDescriptor
- LvcSchematicPlacementRowActions
- LvcSemanticWorldApplier
- GuiLvcCommitMessageDialog
- LvcCommitInfo
- LvcGitRemoteOps
- PreparedCheckout
- GuiLvcTextInputDialog
- .handle
- LvcGitUndoOps
- GuiLvcRecoveryDialog
- GuiLvcRenameBranchDialog
- Branch Action Menu
- Servux Paste Networking
- JGit Progress Monitor
- Semantic Project Editor
- Apply
- LvcLootTablePreview
- GuiLvcProjectCommandListeners
- LvcGuiMessages
- Gitmatica.java
- Reason
- Type
- Operation
- Phase
- Config Handler Lifecycle
- File Browser Widgets
- Refresh Marker Cleanup
- Chunked Task Execution
- Placement Daemon Mixin
- Verifier Start Guard
- Bulk Request Planner
- Project Deletion Confirmation
- GitmaticaInitialization.java
- LvcInputHandler.java
- net.minecraft.nbt.ListTag
- Type
- HUD Overlay Rendering
- Cache Build Phases
- Client Sync Phases
- ModMenu Config Integration
- Scrollbar Mouse Math
- Corrupt Journal Handling
- Git Merge Status
- Git Head Snapshot
- Serialization Exception

## God Nodes (most connected - your core abstractions)
1. `GuiLvcProjectController` - 151 edges
2. `BlockPos` - 146 edges
3. `LvcIntPosition` - 139 edges
4. `LvcTrackingOverlayService` - 121 edges
5. `GitServices` - 120 edges
6. `LvcManifest` - 112 edges
7. `Selection` - 110 edges
8. `LvcRemoteServerApplyTask` - 103 edges
9. `LvcOperationHandle` - 99 edges
10. `LvcChunk` - 91 edges

## Surprising Connections (you probably didn't know these)
- `GitServices` --references--> `ModConfig`  [EXTRACTED]
  src/client/java/org/almond/minecraftgit/client/GitServices.java → src/main/java/org/almond/minecraftgit/config/ModConfig.java
- `Messages` --references--> `ModConfig`  [EXTRACTED]
  src/client/java/org/almond/minecraftgit/client/Messages.java → src/main/java/org/almond/minecraftgit/config/ModConfig.java
- `ApplyService` --references--> `ModConfig`  [EXTRACTED]
  src/client/java/org/almond/minecraftgit/client/world/ApplyService.java → src/main/java/org/almond/minecraftgit/config/ModConfig.java
- `SelectionService` --references--> `ModConfig`  [EXTRACTED]
  src/main/java/org/almond/minecraftgit/selection/SelectionService.java → src/main/java/org/almond/minecraftgit/config/ModConfig.java
- `SnapshotService` --references--> `ModConfig`  [EXTRACTED]
  src/main/java/org/almond/minecraftgit/world/SnapshotService.java → src/main/java/org/almond/minecraftgit/config/ModConfig.java

## Import Cycles
- None detected.

## Communities (137 total, 49 thin omitted)

### Community 0 - "BlockPos"
Cohesion: 0.04
Nodes (20): Session, CommitResult, BlockPos, BlockSnapshot, BuildDiff, EntitySnapshot, Snapshot, QuadrantCsvReader (+12 more)

### Community 1 - "ioexception"
Cohesion: 0.07
Nodes (10): LvcIntegrationFixtures, LvcCaptureEngine, LvcMinecraftWorldReader, LvcUserActionException, LvcContentFormat, LvcSemanticScanMismatch, LvcTrackedBlockCursor, LvcCanonicalNbt (+2 more)

### Community 2 - "Selection"
Cohesion: 0.05
Nodes (10): SelectionCommands, SelectionManager, SelectionRenderer, WandEvents, WorldContext, Selection, SelectionException, SelectionMetadataStore (+2 more)

### Community 3 - "GitServices"
Cohesion: 0.07
Nodes (10): CommandSupport, CommitCommands, GitCommand, PullCommands, RepoCommands, StagingCommands, StatusCommands, GitServices (+2 more)

### Community 4 - "LvcTrackingOverlayService.java"
Cohesion: 0.06
Nodes (9): LvcDiagnostics, LvcProjectPositions, LvcTaskRegistry, LvcTaskScheduling, LvcWorldAccess, LvcWorldBackend, COMMANDS, DIRECT (+1 more)

### Community 5 - "ApplyService.java"
Cohesion: 0.04
Nodes (20): ApplyService, BlockWrite, Job, WorldAccess, BackupException, BackupService, Backup, CommitException (+12 more)

### Community 6 - "list"
Cohesion: 0.05
Nodes (5): Generic, LvcHotkeys, LvcReference, LvcProjectPaths, LvcGuiTextFields

### Community 7 - "RepoService"
Cohesion: 0.05
Nodes (11): PullPlan, RemoteInfo, RepoInfo, RepoMetadata, RepoOptions, RepoService, FetchSummary, PushSummary (+3 more)

### Community 8 - "javax.annotation.Nullable"
Cohesion: 0.04
Nodes (15): LvcBranchMergeOps, LvcGitHistoryOps, LvcSemanticMergeResult, LvcPlayerIdentity, LvcManifest, Content, LvcUpdateAreasResult, LvcManifestJsonCodec (+7 more)

### Community 9 - "ModConfig"
Cohesion: 0.04
Nodes (12): MinecraftGitClient, WandItem, CommitService, ModConfig, DebugLogger, MinecraftGit, RepoLocator, RepoManager (+4 more)

### Community 10 - ".assertEquals"
Cohesion: 0.07
Nodes (7): LvcBranchIntegrationTest, LvcCheckoutUndoIntegrationTest, LvcMergeIntegrationTest, LvcProjectRepositoryIntegrationTest, LvcRepositoryTestSupport, SemanticRepo, LvcSemanticManifestIntegrationTest

### Community 11 - "net.minecraft.core.BlockPos"
Cohesion: 0.06
Nodes (7): LvcVerifierHiddenMismatchIntegrationTest, ThrowingRunnable, GitmaticaVerifierState, VerifierMismatchMetadata, InventoryDetails, VerifierRenderFilter, MixinSchematicVerifier

### Community 12 - "org.junit.jupiter.api.Test"
Cohesion: 0.07
Nodes (8): CommitRequest, Cuboid, CommitInfo, CommitMeta, CuboidTest, SelectionTest, CommitMetaTest, QuadrantTest

### Community 13 - "LvcSemanticRepository"
Cohesion: 0.08
Nodes (11): LvcBranchMergeResult, LvcBranchMergeStatus, FAST_FORWARD, MERGED, UP_TO_DATE, LvcGitBranchOps, LvcGitTreeReader, LvcProject (+3 more)

### Community 14 - "GuiLvcChangeViewer"
Cohesion: 0.06
Nodes (15): GuiLvcChangeViewer, ButtonListener, ChangeCounts, ChangeFilter, ADDED, ALL, CHANGED, INVENTORY (+7 more)

### Community 17 - "LvcChunk"
Cohesion: 0.09
Nodes (4): LvcSemanticChunkStorageIntegrationTest, LvcChunk, BlockEntityRecord, EntityRecord

### Community 18 - "LvcIntPosition"
Cohesion: 0.06
Nodes (13): FakeWorldReader, LvcRemoteSparsePlannerIntegrationTest, LvcBlockStateOnlyWorldReader, LvcCapturePlanner, LvcWorldReader, LvcChunkCoordinate, LvcIntPosition, TargetBlock (+5 more)

### Community 20 - "net.minecraft.client.Minecraft"
Cohesion: 0.05
Nodes (10): LvcTaskEpochAssertions, ICompletionListener, LvcInterruptedOperationPrompts, GitmaticaWorldLoadListener, LvcAuthoritativeClientSyncTask, LvcServerClientSyncPlanTask, Result, LvcTaskEpoch (+2 more)

### Community 21 - "GuiLvcProjectManager"
Cohesion: 0.07
Nodes (17): GuiLvcProjectButtonType, BRANCH_SELECTOR, CHECKOUT_VERSION, CLEAR_AREA, CLOSE_PROJECT, DISCARD_CHANGES, EXPORT, LITEMATICA_MENU (+9 more)

### Community 24 - ".placementAt"
Cohesion: 0.14
Nodes (5): LvcSemanticOverlayCacheIntegrationTest, LvcSemanticRepositoryLifecycleIntegrationTest, LvcSemanticSchematicIntegrationTest, LvcRemoteSparseTargetPlanner, CommandMutation

### Community 25 - "LvcCaptureSession"
Cohesion: 0.09
Nodes (9): LvcCaptureSession, LvcSemanticCommitTask, Phase, CAPTURE, COMMIT, DONE, PUBLISH, Result (+1 more)

### Community 27 - "LvcOperationHandle"
Cohesion: 0.09
Nodes (6): LvcSemanticScanResult, LvcAuthoritativeScanSync, Result, LvcOperationHandle, LvcTaskCallbacks, LvcTickFreezeScope

### Community 28 - "VerifierInventoryPreview"
Cohesion: 0.08
Nodes (5): LvcChangeViewerView, WidgetListLvcChangeViewerEntries, WidgetLvcChangeViewerEntry, HideButtonListener, VerifierInventoryPreview

### Community 29 - "Site"
Cohesion: 0.08
Nodes (11): LvcBranchMergeConflictResolution, BASE, INCOMING, YOURS, LvcMergeObjectResolver, LvcMergeBlockPayload, LvcMergeChunkRef, LvcMergeChunkResult (+3 more)

### Community 30 - "net.minecraft.world.level.Level"
Cohesion: 0.10
Nodes (7): LvcMergeWorkflow, LvcCapturePublishCommitFlow, ActiveSite, LvcSemanticCheckoutPreflight, LvcSemanticProjectOperations, ActiveSemanticProject, SemanticWorldAction

### Community 31 - "Operation"
Cohesion: 0.11
Nodes (14): LvcProjectRecoveryWorkflow, Operation, CHECKOUT, CHECKOUT_BRANCH, CLEAR_AREA, DELETE_VERSION, DISCARD_CHANGES, LOAD_OVERLAY (+6 more)

### Community 32 - "net.minecraft.server.level.ServerLevel"
Cohesion: 0.12
Nodes (8): LvcSemanticSchematicBuilder, BlockInclusionPredicate, BuildSession, BuildStats, ChunkBlock, ChunkObjectReader, ChunkView, RegionView

### Community 33 - "org.spongepowered.asm.mixin.Unique"
Cohesion: 0.09
Nodes (6): GitmaticaPlacementTaskContext, GitmaticaTaskScheduler, GitmaticaTaskSchedulers, MixinPlacementManagerTask, MixinPlacementManagerTaskRebuild, MixinTaskScheduler

### Community 34 - "org.spongepowered.asm.mixin.injection.Inject"
Cohesion: 0.09
Nodes (6): MixinGuiMainMenu, MixinWidgetSchematicEntry, MixinWidgetSchematicPlacement, MixinClientPacketListenerInventory, MixinEntityDataManager, MixinServuxLitematicaHandler

### Community 35 - "LvcSemanticDiscardTask"
Cohesion: 0.09
Nodes (5): LvcSemanticWorldClearResult, Result, LvcSemanticClearTask, LvcSemanticDiscardTask, Result

### Community 36 - "LvcChangeEntry"
Cohesion: 0.12
Nodes (15): Group, Kind, BLOCKS_ADDED, BLOCKS_CHANGED, BLOCKS_REMOVED, BLOCKSTATE_CHANGED, INVENTORIES_CHANGED, Entry (+7 more)

### Community 37 - "Region"
Cohesion: 0.10
Nodes (3): LvcSemanticCaptureScanIntegrationTest, LvcSemanticTestSupport, Region

### Community 38 - "WidgetLvcBranchDropdown"
Cohesion: 0.08
Nodes (3): GuiLvcDeleteBranchDialog, GuiLvcMergeBranchDialog, WidgetLvcBranchDropdown

### Community 40 - "VerifierInventoryOverlay.java"
Cohesion: 0.11
Nodes (3): VerifierInventoryLookup, LocalPlacementPos, VerifierInventorySide

### Community 41 - "GuiLvcWarningConfirmDialog"
Cohesion: 0.09
Nodes (5): GuiLvcDeleteVersionDialog, GuiLvcMergeConflictDialog, GuiLvcWarningConfirmDialog, LvcButtonRowLayout, LvcGuiText

### Community 42 - "LvcSemanticRestoreEngine"
Cohesion: 0.10
Nodes (10): LvcSemanticRestoreEngine, ChunkReader, MutationCallback, Options, PositionCallback, RewriteTarget, TargetMode, CLEAR (+2 more)

### Community 43 - "LvcSemanticCheckoutTask"
Cohesion: 0.09
Nodes (9): LvcTrackedBlockEntityPayload, LvcSemanticCheckoutTask, DiffStats, DiffSummary, Phase, CHECKOUT, RESTORE, Preflight (+1 more)

### Community 44 - "LvcVerifierHiddenMismatchIntegrationTest.java"
Cohesion: 0.09
Nodes (3): LvcSpatialDiffGroupsIntegrationTest, LvcSpatialDiffGroups, PositionedChange

### Community 45 - "LvcHashIndexCodec"
Cohesion: 0.11
Nodes (4): LvcBinaryIO, LvcHashIndexCodec, HashPair, HashRefs

### Community 46 - ".showTaskError"
Cohesion: 0.17
Nodes (3): LvcCheckoutWorkflow, CheckoutTarget, PreflightResult

### Community 47 - "WidgetLvcCommitMetadataPanel"
Cohesion: 0.12
Nodes (3): WidgetLvcCommitMetadataPanel, CommitMetadataLine, WidgetLvcVerticalScrollbar

### Community 48 - "VerifierInventoryOverlay"
Cohesion: 0.11
Nodes (3): VerifierInventoryOverlay, SideMetrics, MixinAbstractContainerScreenInventory

### Community 49 - "Quadrant"
Cohesion: 0.08
Nodes (11): CsvLine, Quadrant, NN, NP, PN, PP, QuadrantCsvWriter, CellKey (+3 more)

### Community 50 - "WidgetLvcBlockPosEditor"
Cohesion: 0.11
Nodes (8): WidgetLvcBlockPosEditor, Axis, X, Y, Z, CoordinateField, CoordinateTextFieldListener, ValueListener

### Community 53 - "WidgetLvcCommitHistoryList"
Cohesion: 0.11
Nodes (3): WidgetLvcCommitHistoryEntry, WidgetLvcCommitHistoryList, WidgetLvcCommitSearchBar

### Community 54 - "net.minecraft.world.item.ItemStack"
Cohesion: 0.09
Nodes (6): VerifierInventorySlotDiff, ADDED, CHANGED, MATCH, REMOVED, MixinInventoryOverlayVerifierInventory

### Community 55 - "MixinOverlayRenderer.java"
Cohesion: 0.11
Nodes (4): LvcBlockInspectionIntegrationTest, MixinOverlayRenderer, MixinWorldRendererSchematic, LvcBlockInspectionPolicy

### Community 56 - ".debug"
Cohesion: 0.10
Nodes (3): LvcAreaWorkflow, LvcOperationCoordinator, ConfirmListener

### Community 57 - "LvcSemanticInitProjectTask"
Cohesion: 0.11
Nodes (8): LvcProjectCreationResult, LvcChunkStagingStore, LvcSemanticInitProjectTask, Phase, CAPTURE, COMMIT, DONE, PUBLISH

### Community 58 - "LvcOperationJournal"
Cohesion: 0.15
Nodes (3): LvcAtomicFiles, LvcOperationJournal, Entry

### Community 59 - "LvcProjectSelectionStorage"
Cohesion: 0.13
Nodes (4): LvcCreateProjectAction, CreateContext, MixinGuiSchematicSaveBase, LvcProjectSelectionStorage

### Community 60 - ".run"
Cohesion: 0.10
Nodes (5): IntegrationTestSupport, ThrowingRunnable, LvcIntegrationTestSuite, LvcRepositoryIntegrationTest, LvcSemanticStorageIntegrationTest

### Community 63 - "LvcSemanticOverlayTask"
Cohesion: 0.12
Nodes (3): LvcTrackingOverlayRevisionResolver, LvcTrackingOverlayRevisionTarget, LvcSemanticOverlayTask

### Community 64 - "LvcProjectCatalog"
Cohesion: 0.11
Nodes (6): VisibleDirectoryFilter, LvcProjectCatalog, CachedProjectSummary, SimpleFileVisitor<>, ProjectSummarySnapshot, SimpleFileVisitor<>

### Community 65 - "net.minecraft.world.level.ChunkPos"
Cohesion: 0.14
Nodes (4): LvcServuxBulkEntityCache, Entry, RequestInfo, LvcServuxWorldReader

### Community 66 - "LvcSemanticExportTask"
Cohesion: 0.13
Nodes (8): LvcExportResult, LvcSemanticExportTask, Phase, BUILD, DONE, WRITE_FILE, LvcLitematicExportFiles, LitematicExportFile

### Community 67 - "fi.dy.masa.litematica.schematic.verifier.SchematicVerifier.BlockMismatch"
Cohesion: 0.15
Nodes (5): LvcVerifierDiffGroups, MismatchAggregate, MismatchKey, PositionedMismatch, GitmaticaVerifiers

### Community 68 - "net.minecraft.world.level.block.state.BlockState"
Cohesion: 0.15
Nodes (3): WidgetLvcBlockStateDiffTooltip, TooltipContent, LvcSparseCommandPasteTask

### Community 69 - "Mode"
Cohesion: 0.11
Nodes (14): LvcRemoteApplyRequest, CheckoutBranch, CheckoutCommit, Clear, DeleteVersion, Discard, Merge, Mode (+6 more)

### Community 71 - "GitmaticaIcons"
Cohesion: 0.11
Nodes (9): GitmaticaButtonIcons, FOLDER, GitmaticaIcons, ARROW_RIGHT, BRANCH, CHECK, DETACHED_HEAD, SCHEMATIC_TYPE_FILE (+1 more)

### Community 72 - ".assertTrue"
Cohesion: 0.18
Nodes (4): Report, SelectionStatus, RepoServiceTest, StatusServiceTest

### Community 73 - "ButtonType"
Cohesion: 0.11
Nodes (11): ButtonListener, ButtonType, ANALYZE_AREA, CHANGE_CORNER_MODE, CHANGE_SELECTION_MODE, LITEMATICA_MENU, MANUAL_ORIGIN, NEW_SUB_REGION (+3 more)

### Community 74 - "org.spongepowered.asm.mixin.Mixin"
Cohesion: 0.14
Nodes (4): MixinBlockMismatchInfo, MixinInventoryOverlayVerifierEmptySlots, MixinMinecraftGui, MixinMultiPlayerGameModeInventory

### Community 76 - "Reason"
Cohesion: 0.12
Nodes (11): LvcFriendlyErrorsIntegrationTest, LvcFriendlyErrors, FriendlyMessage, Reason, MISSING_HEAD, MISSING_PLACEMENT, NO_AUTHORITATIVE_WORLD, OUT_OF_WORLD_BOUNDS (+3 more)

### Community 77 - "LvcSiteWorkPlan"
Cohesion: 0.14
Nodes (5): Result, ObjectIdResolver, LvcSiteWorkPlan, ChunkWork, LvcSemanticScanMismatchSampler

### Community 78 - "WidgetLvcProjectSubRegion"
Cohesion: 0.13
Nodes (7): WidgetLvcProjectSubRegion, ButtonListener, ButtonType, CONFIGURE, REMOVE, RENAME, WidgetLvcProjectSubRegionList

### Community 80 - ".info"
Cohesion: 0.14
Nodes (4): LvcTaskRegistryIntegrationTest, LvcVerifierStartWorkflow, ICompletionListener, BackgroundOperationKey

### Community 81 - ".trackingOverlayKey"
Cohesion: 0.19
Nodes (3): LvcTrackingOverlayEntry, LvcTrackingOverlayRegistry, OverlayTarget

### Community 84 - ".init"
Cohesion: 0.18
Nodes (4): LvcClientServerStaleScanTask, Result, LvcSemanticTaskContext, ActiveProject

### Community 86 - "GuiLvcConfigs"
Cohesion: 0.16
Nodes (6): GuiLvcConfigs, ButtonListener, ConfigGuiTab, ALL, GENERIC, HOTKEYS

### Community 88 - "LvcTrackingOverlayDescriptor"
Cohesion: 0.16
Nodes (5): LvcTrackingOverlayDescriptor, LvcTrackingOverlayDescriptorStore, LvcTrackingOverlayRevision, CURRENT, PARENT

### Community 89 - "LvcSchematicPlacementRowActions"
Cohesion: 0.22
Nodes (5): LvcSchematicPlacementRowActions, FocusAction, ScreenTarget, PROJECT_EDITOR, PROJECT_MANAGER

### Community 94 - "PreparedCheckout"
Cohesion: 0.15
Nodes (5): LvcCommitChunkCache, CommitObjectKey, LinkedHashMap<>, Stats, PreparedCheckout

### Community 96 - ".handle"
Cohesion: 0.19
Nodes (4): LvcKeyCallbacks, ProjectHotkeyCallback, LvcHotkeyActions, MixinKeyCallbackHotkeys

### Community 97 - "LvcGitUndoOps"
Cohesion: 0.18
Nodes (3): LvcGitUndoOps, LvcLatestCommitUndoResult, LvcLatestCommitUndoTarget

### Community 100 - "Branch Action Menu"
Cohesion: 0.19
Nodes (6): WidgetLvcBranchActionMenu, Action, CREATE, DELETE, MERGE, RENAME

### Community 103 - "Semantic Project Editor"
Cohesion: 0.28
Nodes (3): LvcProjectEditorState, LvcSemanticProjectEditor, ActiveSemanticProject

### Community 105 - "LvcLootTablePreview"
Cohesion: 0.22
Nodes (6): LvcLootTablePreview, LootReference, Result, FAILED, MATERIALIZED, UNCHANGED

### Community 106 - "GuiLvcProjectCommandListeners"
Cohesion: 0.21
Nodes (5): GuiLvcProjectCommandListeners, ButtonListener, CommitMessageSetter, ResetAndCheckoutCommitConfirmListener, UpdateAreasConfirmListener

### Community 107 - "LvcGuiMessages"
Cohesion: 0.21
Nodes (3): LvcGuiMessages, CenteredMessage, RenderedMessage

### Community 109 - "Reason"
Cohesion: 0.17
Nodes (11): LvcMergeConflictException, Reason, BLOCK_PAYLOAD, CHUNK_ADD, CHUNK_DELETE, CHUNK_SHAPE, MANIFEST_METADATA, NO_MERGE_BASE (+3 more)

### Community 110 - "Type"
Cohesion: 0.15
Nodes (13): Type, FILTER_ADDED, FILTER_ALL, FILTER_CHANGED, FILTER_INVENTORY, FILTER_REMOVED, RESET_IGNORED, RESET_VERIFIER (+5 more)

### Community 111 - "Operation"
Cohesion: 0.17
Nodes (12): Operation, CHECKOUT, CLEAR, DELETE_VERSION, DISCARD, INIT, MERGE, SAVE (+4 more)

### Community 112 - "Phase"
Cohesion: 0.15
Nodes (12): Phase, BUILD, CLEAR_ENTITIES, CLEAR_FURNACE_XP, DONE, FINISH, PREPARE_SERVUX_PAYLOAD, REQUEST_SERVUX_DATA (+4 more)

### Community 125 - "Type"
Cohesion: 0.22
Nodes (7): ButtonListener, Type, CLONE_PROJECT, CREATE_PROJECT, DELETE_PROJECT, LITEMATICA_MENU, OPEN_PROJECT

### Community 128 - "Cache Build Phases"
Cohesion: 0.25
Nodes (7): Phase, ADD_OVERLAY, BUILD, DONE, LOAD_CACHE, RELOAD_CACHE, WRITE_CACHE

### Community 129 - "Client Sync Phases"
Cohesion: 0.29
Nodes (6): Phase, CLIENT_SYNC, COMPLETE, INITIAL_REWRITE, INITIAL_SCAN, RESTORE_ENTITIES

### Community 134 - "Git Merge Status"
Cohesion: 0.50
Nodes (4): Type, DIVERGED, FAST_FORWARD, UP_TO_DATE

## Knowledge Gaps
- **184 isolated node(s):** `CREATE`, `DELETE`, `MERGE`, `RENAME`, `FAILED` (+179 more)
  These have ≤1 connection - possible missing edges. (Counts symbols only; 622 node(s) total have ≤1 connection when file, concept and rationale nodes are included.)
- **49 thin communities (<3 nodes) omitted from report** — run `graphify query` to explore isolated nodes.

## Suggested Questions
_Questions this graph is uniquely positioned to answer:_

- **Why does `BlockPos` connect `BlockPos` to `net.minecraft.world.level.ChunkPos`, `Selection`, `GitServices`, `ioexception`, `ApplyService.java`, `list`, `RepoService`, `.assertTrue`, `ModConfig`, `.assertEquals`, `org.junit.jupiter.api.Test`, `path`, `LvcChunk`, `LvcIntPosition`, `Quadrant`, `net.minecraft.nbt.CompoundTag`, `.placementAt`, `LvcProjectSelectionStorage`?**
  _High betweenness centrality (0.049) - this node is a cross-community bridge._
- **Are the 19 inferred relationships involving `BlockPos` (e.g. with `.remoteCommandSparsePlannerBuildsBlockStateOnlySchematic()` and `.projectServiceCreatesEmptyBrowserProjectWithoutCommit()`) actually correct?**
  _`BlockPos` has 19 INFERRED edges - model-reasoned connections that need verification._
- **What connects `CREATE`, `DELETE`, `MERGE` to the rest of the system?**
  _184 weakly-connected nodes found - possible missing edges._
- **Should `BlockPos` be split into smaller, more focused modules?**
  _Cohesion score 0.03887510339123242 - nodes in this community are weakly interconnected._
- **Why does `LvcIntPosition` connect `LvcIntPosition` to `ioexception`, `LvcTrackingOverlayService.java`, `list`, `.assertEquals`, `LvcSemanticRepository`, `LvcChunk`, `.placementAt`, `Site`, `net.minecraft.server.level.ServerLevel`, `LvcSemanticDiscardTask`, `Region`, `LvcSemanticRestoreEngine`, `.debug`, `net.minecraft.world.level.ChunkPos`, `LvcSiteWorkPlan`, `net.minecraft.nbt.CompoundTag`, `LvcSemanticWorldApplier`, `PreparedCheckout`, `Bulk Request Planner`?**
  _High betweenness centrality (0.036) - this node is a cross-community bridge._
- **Should `ioexception` be split into smaller, more focused modules?**
  _Cohesion score 0.0662734212352533 - nodes in this community are weakly interconnected._
- **Why does `GuiLvcProjectController` connect `GuiLvcProjectController` to `GuiLvcRenameBranchDialog`, `LvcTrackingOverlayService.java`, `WidgetLvcBranchDropdown`, `.show`, `GuiLvcProjectCommandListeners`, `.showTaskError`, `GuiLvcProjectManager`, `.debug`, `LvcCommitInfo`, `net.minecraft.world.level.Level`, `Operation`?**
  _High betweenness centrality (0.033) - this node is a cross-community bridge._