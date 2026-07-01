# PrimeVue Catalog

Use this file to route a task to the right component reference or official Markdown page. For uncommon props, slots, events, or Pass Through sections, fetch `https://primevue.dev/<slug>.md`.

## Guides

| Area | Docs | Local reference |
|---|---|---|
| Installation and configuration | `/installation`, `/configuration`, `/vite`, `/nuxt`, `/laravel`, `/cdn`, `/autoimport` | `setup.md` |
| Styled, unstyled, Tailwind | `/styled`, `/unstyled`, `/tailwind` | `theming.md` |
| Pass Through | `/passthrough` | `passthrough.md` |
| Icons | `/icons`, `/customicons` | `setup.md` |
| Forms | `/forms` | `forms.md`, `inputs.md` |
| Accessibility, animations, RTL | `/guides/accessibility`, `/guides/animations`, `/guides/rtl` | `accessibility.md`, `directives-misc.md` |
| Migration | `/migration/v4`, `/migration/v5` | `migration.md` |

## Import Rule

Most components import from `primevue/<slug>` where `<slug>` is the docs slug in lowercase, for example `primevue/button`, `primevue/datatable`, `primevue/datepicker`. Directives and services use their documented paths, for example `primevue/tooltip`, `primevue/toastservice`, `primevue/useconfirm`.

## Form Inputs

| Component | Slug / import | Purpose |
|---|---|---|
| AutoComplete | `autocomplete` | Suggestions while typing |
| CascadeSelect | `cascadeselect` | Nested option selection |
| Checkbox | `checkbox` | Boolean or multi-value selection |
| ColorPicker | `colorpicker` | Color selection |
| DatePicker | `datepicker` | Date, time, range, multiple dates |
| FloatLabel | `floatlabel` | Floating input labels |
| IconField / InputIcon | `iconfield`, `inputicon` | Inputs with icons |
| IftaLabel | `iftalabel` | In-field top-aligned label |
| InputColor | `inputcolor` | Composable color picker input |
| InputGroup / InputGroupAddon | `inputgroup`, `inputgroupaddon` | Group inputs with addons/buttons |
| InputMask / Mask | `inputmask`, `mask` | Formatted text entry |
| InputNumber | `inputnumber` | Localized numeric/currency/percent input |
| InputOtp | `inputotp` | One-time password entry |
| InputPassword / Password | `inputpassword`, `password` | Password entry and strength meter |
| InputTags | `inputtags` | Multiple tag entry |
| InputText | `inputtext` | Text input |
| KeyFilter | `keyfilter` | Restrict key strokes |
| Knob | `knob` | Dial number input |
| Label | `label` | Accessible label helper |
| Listbox | `listbox` | Single or multiple list selection |
| MultiSelect | `multiselect` | Multi-option selection |
| RadioButton | `radiobutton` | Single choice among options |
| Rating | `rating` | Star rating input |
| Select | `select` | Dropdown selection |
| SelectButton | `selectbutton` | Button-based selection |
| Slider | `slider` | Range or single numeric input |
| Textarea | `textarea` | Multi-line text input |
| ToggleButton | `togglebutton` | Boolean button input |
| ToggleSwitch | `toggleswitch` | Boolean switch input |
| TreeSelect | `treeselect` | Hierarchical selection |

## Buttons, Status, And Feedback

| Component | Slug / import | Purpose |
|---|---|---|
| Badge | `badge` | Small count/status indicator |
| Button | `button` | Primary actions |
| Chip | `chip` | Entity/tag chips |
| Message | `message` | Inline feedback |
| MeterGroup | `metergroup` | Scalar measurements |
| ProgressBar | `progressbar` | Determinate/indeterminate progress |
| ProgressSpinner | `progressspinner` | Loading spinner |
| SplitButton | `splitbutton` | Primary action plus menu |
| Tag | `tag` | Categorization/status label |
| Toast | `toast` | Overlay feedback service |

## Data And Lists

| Component | Slug / import | Purpose |
|---|---|---|
| DataTable / Column / ColumnGroup / Row | `datatable`, `column`, `columngroup`, `row` | Tabular data |
| DataView | `dataview` | Grid/list records |
| OrderList | `orderlist` | Reorder a collection |
| OrganizationChart | `organizationchart` | Hierarchical org visualization |
| Paginator | `paginator` | Standalone pagination |
| PickList | `picklist` | Move items between lists |
| Tree | `tree` | Hierarchical nodes |
| TreeTable | `treetable` | Hierarchical tabular data |
| VirtualScroller | `virtualscroller` | Large list virtualization |

## Overlay And Menus

| Component | Slug / import | Purpose |
|---|---|---|
| ConfirmDialog | `confirmdialog` | Modal confirmation service |
| ConfirmPopup | `confirmpopup` | Targeted confirmation popup |
| ContextMenu | `contextmenu` | Right-click menu |
| Dialog | `dialog` | Modal or non-modal window |
| Drawer / Sidebar | `drawer`, `sidebar` | Off-canvas panel |
| DynamicDialog | `dynamicdialog` | Programmatic dialog service |
| Popover | `popover` | Targeted overlay content |
| Tooltip | `tooltip` | Advisory hover/focus text |

## Navigation

| Component | Slug / import | Purpose |
|---|---|---|
| Breadcrumb | `breadcrumb` | Page hierarchy |
| CommandMenu | `commandmenu` | Search-driven command palette |
| Dock | `dock` | Dock-style navigation |
| MegaMenu | `megamenu` | Large multi-column navigation |
| Menu | `menu` | Static or popup action menu |
| Menubar | `menubar` | Horizontal navigation |
| PanelMenu | `panelmenu` | Accordion tree menu |
| SpeedDial | `speeddial` | Floating action menu |
| Steps | `steps` | Wizard progress |
| TabMenu | `tabmenu` | Legacy tab navigation if present |
| TieredMenu | `tieredmenu` | Nested overlay menu |

## Panels, Layout, And Content

| Component | Slug / import | Purpose |
|---|---|---|
| Accordion | `accordion` | Collapsible panels |
| BlockUI | `blockui` | Block interaction for region/page |
| Card | `card` | Content card |
| DeferredContent | `deferredcontent` | Lazy render when visible |
| Divider | `divider` | Content separator |
| Fieldset | `fieldset` | Grouped content with legend |
| Fluid | `fluid` | Full-width descendant inputs |
| Inplace | `inplace` | Click-to-edit display/content |
| Panel | `panel` | Container with optional toggle |
| ScrollArea / ScrollPanel | `scrollarea`, `scrollpanel` | Custom scroll containers |
| ScrollTop | `scrolltop` | Back-to-top affordance |
| Skeleton | `skeleton` | Loading placeholder |
| Splitter / SplitterPanel | `splitter`, `splitterpanel` | Resizable panes |
| Stepper / StepList / StepPanel | `stepper`, `step`, `steplist`, `steppanel` | Step-by-step workflow |
| Tabs / TabList / Tab / TabPanels / TabPanel | `tabs`, `tablist`, `tab`, `tabpanels`, `tabpanel` | Tabbed content |
| Timeline | `timeline` | Event sequence |
| Toolbar | `toolbar` | Action grouping |

## Media, Upload, And Rich Content

| Component | Slug / import | Purpose |
|---|---|---|
| Avatar / AvatarGroup | `avatar`, `avatargroup` | User/entity image or initials |
| Carousel | `carousel` | Content slider |
| Chart | `chart` | Chart.js wrapper |
| Compare / ImageCompare | `compare`, `imagecompare` | Before/after slider |
| Editor | `editor` | Quill rich text editor |
| FileUpload | `fileupload` | Advanced uploads |
| Galleria / Gallery | `galleria`, `gallery` | Image gallery/viewer |
| Image | `image` | Image with preview/transform |

## Directives And Utilities

| Feature | Slug / import | Purpose |
|---|---|---|
| AnimateOnScroll | `animateonscroll` | Apply animation classes on viewport enter/leave |
| FocusTrap | `focustrap` | Keep tab focus within a DOM subtree |
| Ripple | `ripple` | Material-style ripple effect |
| StyleClass | `styleclass` | Declarative class enter/leave/toggle |
| Terminal | `terminal` | Command-line UI |
