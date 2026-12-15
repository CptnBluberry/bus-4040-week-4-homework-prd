# Week 9 - Speaker Selection List Feature

## ✅ What Was Built

### Speaker Selection List
Implemented a speaker selection system that allows users to build a custom list of speakers for export:

### Files Modified

#### ViewModels/
1. **SearchViewModel.cs** - Selection list logic
   - `SelectedSpeakers` - Observable collection of selected speakers
   - `AddToSelection()` - Add speaker to list (prevents duplicates)
   - `RemoveFromSelection()` - Remove speaker from list
   - `ClearSelection()` - Clear all speakers
   - `ExportSelectionCommand()` - Placeholder for PDF export
   - `SelectedSpeakerCount` - Property for UI binding

#### Views/
2. **SearchView.axaml** - Updated UI layout
   - Added "➕ Add to List" button to each search result card
   - Added Selection List panel on the right side
   - Shows count of selected speakers
   - Individual remove buttons (✕) for each speaker
   - "📄 Export to PDF" button (placeholder)
   - "Clear List" button

## 🎯 Features

### Add to Selection
- Click **"➕ Add to List"** on any search result card
- Speaker is added to the selection list on the right
- Status message shows: "Added [Name] to selection list (X total)"
- Duplicate prevention: If speaker already in list, shows "already in selection list"

### Selection List Panel
- **Header**: Shows "📋 Selection List" with count badge
- **List**: Scrollable list of selected speakers
- **Individual Remove**: Each speaker has an ✕ button to remove just that speaker
- **Status**: Shows "Speakers selected for export" subtitle

### Action Buttons
- **📄 Export to PDF**: Placeholder for future PDF export (QuestPDF integration)
- **Clear List**: Removes all speakers from selection

## 📋 Requirements Met

### FR-09 (Must) - Search (Extended)
✅ Search functionality now includes selection capability

### Future: FR-16 (Must) - PDF Export
⏳ Selection list is the foundation for PDF export
   - Currently a placeholder
   - Will export the selected speakers list

## 🧪 How to Test

1. **Launch the app**: `$env:CustomAfterMicrosoftCommonTargets = ''; dotnet run`
2. **Search for speakers** (e.g., "Moore")
3. **Add speakers to list**:
   - Click "➕ Add to List" on Julia Struble
   - Click "➕ Add to List" on Dick Moore
   - Click "➕ Add to List" on another speaker
4. **Verify selection list**:
   - Right panel shows "📋 Selection List 3"
   - All three names appear in the list
   - Each has an ✕ button
5. **Remove a speaker**:
   - Click ✕ on one speaker
   - Count updates to "2"
6. **Try to add duplicate**:
   - Click "➕ Add to List" on the same speaker again
   - Status shows: "[Name] is already in the selection list"
7. **Clear list**:
   - Click "Clear List"
   - All speakers removed
   - Count shows "0"
8. **Export (placeholder)**:
   - Add 2-3 speakers
   - Click "📄 Export to PDF"
   - Status shows: "PDF export not yet implemented. Would export: [names]"

## 💡 Technical Implementation

### Data Flow
```
1. User searches for speakers
2. Results appear in center panel
3. User clicks "Add to List" on a card
4. AddToSelectionCommand() fires
5. Speaker added to SelectedSpeakers collection
6. UI automatically updates (ObservableCollection)
7. Count badge updates
8. Speaker appears in right panel list
```

### Command Structure
```csharp
[RelayCommand]
private void AddToSelection(int speakerId)
{
    var speaker = SearchResults.FirstOrDefault(s => s.SpeakerId == speakerId);
    if (speaker != null)
    {
        AddToSelection(speakerId, speaker.Name);
    }
}

[RelayCommand]
private void RemoveFromSelectionCommand(int speakerId)
{
    RemoveFromSelection(speakerId);
}

[RelayCommand]
private void ClearSelectionCommand()
{
    ClearSelection();
}

[RelayCommand]
private void ExportSelectionCommand()
{
    // TODO: Implement QuestPDF PDF generation
    StatusMessage = $"Would export: {string.Join(", ", SelectedSpeakers.Select(s => s.Name))}";
}
```

### SelectedSpeaker Model
```csharp
public class SelectedSpeaker
{
    public int SpeakerId { get; set; }
    public required string Name { get; set; }
    public DateTime AddedDate { get; set; }
}
```

## 🚀 Next Steps (PDF Export)

To complete FR-16, implement PDF export using QuestPDF:

### Option 1: Simple Speaker List PDF
```csharp
Document.Create(container =>
{
    container.Page(page =>
    {
        page.Size(PageSizes.A4);
        page.Margin(40);
        
        page.Content()
            .Column(col =>
            {
                col.Item().Text("Speaker Selection List")
                    .FontSize(24).Bold();
                
                col.Item().Spacing(20);
                
                foreach (var speaker in SelectedSpeakers)
                {
                    col.Item().Text(speaker.Name)
                        .FontSize(14);
                }
            });
    });
}).GeneratePdf("speakers.pdf");
```

### Option 2: Full Event Schedule PDF
- Export with event details
- Group by program/year
- Include affiliations and titles

## ✅ Code Quality

- ✅ **Observable Collections**: Automatic UI updates
- ✅ **Command Pattern**: Clean separation of concerns
- ✅ **Duplicate Prevention**: Smart checking
- ✅ **User Feedback**: Status messages for all actions
- ✅ **Clean UX**: Intuitive buttons and layout
- ✅ **Scalable**: Ready for PDF export implementation

## 📊 Requirements Status

| Requirement | Priority | Status |
|---|---|---|
| FR-05 (Add/Edit/Delete) | Must | ✅ Complete |
| FR-06 (Prevent destructive edits) | Must | ✅ Complete |
| FR-09 (Search) | Must | ✅ Complete |
| FR-16 (PDF Export) | Must | ⏳ **Foundation built** |

---

**Status**: ✅ Speaker Selection List Complete - PDF Export Ready for Implementation  
**Version**: v0.9  
**Date**: Week 9
