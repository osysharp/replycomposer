# Osysharp.ReplyComposer — changes

## 1.0.0
- Code is grouped where a reader looks for it: sending and drafts on `ComposerDraft` (`ComposerDraft.Send(…)`,
  `ComposerDraft.Save(…)`), what the app's target answers on `ComposerTarget` (`ComposerTarget.Open(kind, item)`,
  `ComposerTarget.KeepFile(…)`, `ComposerTarget.OutgoingReply`), placeholders on `ReplyPlaceholder` (`ReplyPlaceholder.Fill(…)`),
  saved replies and macros on their entities (`SavedReply.Save(…)`, `SavedReply.Use(…)`, `Macro.Save(…)`, `Macro.Apply(…)`),
  and the text editing helpers on `TextEdit`. Names say what they do without a query verb (`RemoveMacro` → `Macro.Withdraw`).
  Entities, pages and the app's `ComposerSetup` keep their names.
- Grouped into classes (`osy restructure`). Calls move:
  - `ActionsFor(…)` → `Macro.ActionsFor(…)`
  - `ApplyMacro(…)` → `Macro.Apply(…)`
  - `ComposerMentionable(…)` → `ComposerTarget.Mentionables(…)`
  - `ComposerOpening` → `ComposerTarget.Opening` (a class)
  - `ComposerSend` → `ComposerTarget.OutgoingReply` (a class)
  - `Fill(…)` → `ReplyPlaceholder.Fill(…)`
  - `FilledText` → `ReplyPlaceholder.FilledText` (a class)
  - `FormDraftsFor(…)` → `Macro.FormDraftsFor(…)`
  - `FormStep(…)` → `Macro.FormStep(…)`
  - `Insert(…)` → `TextEdit.Insert(…)`
  - `InsertSavedReply(…)` → `SavedReply.Use(…)`
  - `KeepComposerFile(…)` → `ComposerTarget.KeepFile(…)`
  - `Lines(…)` → `TextEdit.Lines(…)`
  - `Linked(…)` → `TextEdit.Linked(…)`
  - `MacroAction` → `Macro.StepAction` (a class)
  - `MentionAt(…)` → `TextEdit.MentionAt(…)`
  - `MentionChoice` → `ComposerTarget.MentionChoice` (a class)
  - `Names(…)` → `ComposerTarget.Names(…)`
  - `OpenComposer(…)` → `ComposerTarget.Open(…)`
  - `PickMention(…)` → `TextEdit.PickMention(…)`
  - `PlaceholderInfo` → `ReplyPlaceholder.Info` (a class)
  - `PrepareDraft(…)` → `ComposerDraft.PrepareDraft(…)`
  - `SaveDraft(…)` → `ComposerDraft.Save(…)`
  - `SaveMacro(…)` → `Macro.Save(…)`
  - `SaveSavedReply(…)` → `SavedReply.Save(…)`
  - `SendFromComposer(…)` → `ComposerDraft.Send(…)`
  - `TakePreparedDraft(…)` → `ComposerDraft.TakePreparedDraft(…)`
  - `UseCount` → `ComposerUse.Tally` (a class)
  - `UsesOf(…)` → `ComposerUse.Counts(…)`
  - `Wrap(…)` → `TextEdit.Wrap(…)`
- No longer public, so a project cannot call them: `CleanFileName(…)`, `KeepPrivately(…)`, `ReplaceKey(…)`. They are the package's own now. Also no longer public: `Clamp(…)`, `DeleteDraft(…)`, `DiscardAfterSend(…)`, `FirstWords(…)`, `IsNumbered(…)`, `KeysIn(…)`, `LeftIn(…)`, `ListWords(…)`, `Matches(…)`, `MentionsIn(…)`, `PlaceholderProblem(…)`, `RunSteps(…)`, `SignatureLines(…)`, `SizeOf(…)`, `StepLabel(…)`, `StepProblem(…)`, `StepValues(…)`, `TargetFor(…)`, `ValuesJson(…)`.
- A constant moves: `DraftKeeps` → `ComposerTarget.DraftKeeps`.
- The kit's own pages call these from the browser, so each is a door that asks the app's `ComposesReplies`:
  `ComposerWriting(…)` → `ComposerTarget.NoteWriting(…)`, `DiscardDraft(…)` → `ComposerDraft.Discard(…)`,
  `KeepsTeamReplies()` → `SavedReply.KeepsTeamReplies()`, `PlaceholdersFor(…)` → `ReplyPlaceholder.ForKind(…)`,
  `RemoveMacro(…)` → `Macro.Withdraw(…)`, `RemoveSavedReply(…)` → `SavedReply.Withdraw(…)`, `StepsOf(…)` → `MacroStep.Staged(…)`.
- Published tools, actions and actors keep their names: what calls them by name is unchanged.
- A project moves when it bumps the kit: `use Osysharp.ReplyComposer@1;`, then the calls above.
