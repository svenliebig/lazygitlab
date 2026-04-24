# 6. Runtime View

## Scenario 1 — Application Startup (First Run, No Config)

```
main()
  │
  ├─ config.Load(flags)
  │   └─ reads ~/.config/lazygitlab/config.json  → not found, returns empty Config
  │
  ├─ cfg.IsComplete() → false  (no credentials)
  │
  ├─ gitlabClient = nil
  │
  └─ tui.New(cfg, nil)
       └─ cfg incomplete → activeModal = modalAuth
       └─ tea.NewProgram(model, tea.WithAltScreen()).Run()
            │
            ├─ WindowSizeMsg → updateChildSizes()
            │
            └─ authModal rendered as overlay
                 └─ user fills GitLab URL and Personal Access Token, presses Enter
                      └─ AuthCompletedMsg{URL, Token}
                           ├─ config.Save(cfg) → ~/.config/lazygitlab/config.json
                           ├─ gitlabClient = gitlab.NewClient(url, token)
                           └─ activeModal = modalNone → home view shown
```

---

## Scenario 2 — Loading Open Merge Requests

```
Application starts (credentials present) OR user presses "r"
  └─ fetchMRsCmd(gitlabClient) dispatched as tea.Cmd
       │
       └─ gitlab.Client.ListOpenMRs(ctx)
            └─ GET /api/v4/merge_requests
                 params: state=opened&scope=created_by_me&order_by=updated_at
                 header: PRIVATE-TOKEN: <token>
            └─ Parse JSON → []MergeRequest
            └─ return MRListLoadedMsg{MRs: [...]}

Root model receives MRListLoadedMsg
  ├─ allMRs = msg.MRs
  ├─ mrListView = NewMRListModel(allMRs, width, height-2)
  ├─ currentView = viewMRList
  ├─ currentMR = mrListView.CurrentMR()   ← first MR
  └─ loading = false → split-panel rendered
       └─ triggers fetchPipelinesCmd(currentMR) automatically
```

---

## Scenario 3 — Fetching Pipelines for the Current MR

```
MRListLoadedMsg received OR cursor moves to a new MR
  └─ fetchPipelinesCmd(gitlabClient, currentMR) dispatched as tea.Cmd
       │
       └─ gitlab.Client.GetMRPipelines(ctx, projectID, mrIID)
            └─ GET /api/v4/projects/:id/merge_requests/:mr_iid/pipelines
                 header: PRIVATE-TOKEN: <token>
            └─ Parse JSON → []Pipeline
            └─ return PipelinesLoadedMsg{MRIID: mrIID, Pipelines: [...]}

Root model receives PipelinesLoadedMsg
  ├─ if msg.MRIID == currentMR.IID  (still the same MR)
  │   └─ mrListView = mrListView.SetPipelines(pipelines)
  │        └─ right panel content rebuilt via buildPipelineDetail()
  └─ (if MR changed while fetching, result is discarded)
```

---

## Scenario 4 — Navigating the Split Panel

```
User presses "j" (or ↓)
  └─ handleKey → no modal, not Esc
       └─ updateActiveChild(KeyMsg{"j"})
            └─ mrListView.Update(KeyMsg{"j"})
                 ├─ focusRight = false → delegate to list.Model
                 ├─ list.Model handles "j" → cursor moves down
                 ├─ currentMR = mrListView.CurrentMR()
                 └─ triggers fetchPipelinesCmd(newCurrentMR)

User presses "Enter"
  └─ mrListView.Update(KeyMsg{"enter"})
       └─ focusRight = false, MRs not empty
       └─ focusRight = true
       └─ status bar shows "j/k:scroll  esc:back  o:open  y:copy"

User presses "Esc"
  └─ handleKey("esc")
       └─ mrListView.IsFocusRight() = true
       └─ mrListView = mrListView.BlurRight()
       └─ focusRight = false, list regains focus
```

---

## Scenario 5 — Opening an MR in the Browser

```
User presses "o" (currentMR != nil)
  └─ handleKey("o")
       └─ browser.Open(currentMR.WebURL)
            └─ exec.Command("open", url)   (macOS)
            └─ exec.Command("xdg-open", url) (Linux)
       └─ statusMsg = "Opened in browser"
```

---

## Scenario 6 — Copying MR URL

```
User presses "y" (currentMR != nil)
  └─ handleKey("y")
       └─ copyModal = NewCopyModal()
       └─ activeModal = modalCopy

copyModal renders:
  "> u  Copy MR URL"

User presses "u" (or Enter on highlighted option)
  └─ copyModal.Update(KeyMsg{"u"})
       └─ return CopyActionMsg{Action: "url"}

Root model receives CopyActionMsg{Action: "url"}
  └─ clipboard.Write(currentMR.WebURL)
  └─ activeModal = modalNone
  └─ statusMsg = "Copied!"
```

---

## Scenario 7 — Refreshing the MR List

```
User presses "r"
  └─ handleKey("r")
       └─ loading = true
       └─ return fetchMRsCmd(gitlabClient)  ← tea.Cmd

(same flow as Scenario 2 from fetchMRsCmd onward)
```
