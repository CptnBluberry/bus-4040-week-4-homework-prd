# Week 7 - Add/Edit Speaker Functionality (FR-05)

## ✅ What Was Built

### Speaker CRUD Operations
Created a complete form-based interface for adding, editing, and managing speakers with support for:
- **Basic Information**: Name, affiliation, notes
- **Name Aliases**: Manage multiple name variants (e.g., "Dick Moore", "Richard Moore", "R. Moore")
- **Event History**: Link speakers to events with custom titles and affiliations per event

### Files Created

#### ViewModels/
1. **AddEditSpeakerWindowModel.cs** - Form logic and validation
   - Add/Edit mode detection
   - Alias management (add/remove)
   - Event linking management
   - Save validation and persistence
   - Helper view models: `SpeakerAliasViewModel`, `SpeakerEventViewModel`

#### Views/
2. **AddEditSpeakerWindow.axaml** - Beautiful form UI with Lily Pond theme
   - Three main sections:
     - Basic Information card
     - Name Aliases card with dynamic add/remove
     - Event History card with dynamic add/remove
   - Styled buttons with moss green accent for "Add Speaker"
   - Status message display

### Key Features

#### Form Sections

**Basic Information**
- Speaker Name (required field with validation)
- Affiliation/Company
- Additional Notes

**Name Aliases**
- Click "+ Add Alias" to add new name variants
- Supports unlimited aliases per speaker
- Aliases enable searching by any name variant
- Example: "Dick Moore" can be found by searching "Richard", "R. Moore", etc.

**Event History**
- Link speakers to existing events
- Set custom title at each event (e.g., "VP of Operations")
- Set custom affiliation at each event
- Track speaker's complete history across multiple events

#### Validation
- Speaker name is required
- Empty aliases are automatically filtered out
- Only linked events with valid EventId are saved

### Technical Implementation

#### MVVM Pattern
- ViewModel handles all business logic
- View subscribes to `AddSpeakerRequested` event
- Commands: `AddAliasCommand`, `RemoveAliasCommand`, `AddEventCommand`, `RemoveEventCommand`, `SaveCommand`

#### Data Flow
1. User clicks "+ Add Speaker" button in SearchView
2. `AddSpeakerRequested` event fires
3. Parent window opens `AddEditSpeakerWindow` dialog
4. User fills out form
5. Click "Save Speaker" → `SaveAsync()` validates and persists
6. Dialog closes and returns to SearchView

#### Database Schema Used
```csharp
Speaker {
    SpeakerId (PK)
    Name
    Affiliation
    Notes
    CreatedDate
    
    Aliases: ICollection<SpeakerAlias>
    SpeakerEvents: ICollection<SpeakerEvent>
}

SpeakerAlias {
    AliasId (PK)
    SpeakerId (FK)
    AliasName
    SourceFile
}

SpeakerEvent {
    SpeakerId (PK, FK)
    EventId (PK, FK)
    TitleAtEvent
    AffiliationAtEvent
    Notes
}
```

### UI/UX Features
- **Lily Pond Theme**: Dark green background with beige text
- **Moss Green Accent**: "Add Speaker" button stands out
- **Bold Button Text**: Improved readability
- **Thicker Borders**: Better visual definition
- **Card-Based Layout**: Clear section separation
- **Responsive Design**: Scrollable form for all content

## 🎯 How to Test

1. **Launch the app**: `$env:CustomAfterMicrosoftCommonTargets = ''; dotnet run`
2. **Navigate to Search tab**
3. **Click "+ Add Speaker" button** (moss green, left sidebar)
4. **Fill out the form**:
   - Enter speaker name (required)
   - Add affiliation
   - Click "+ Add Alias" to add name variants
   - Click "+ Add Event" to link to events
5. **Click "Save Speaker"**
6. **Verify speaker appears in search results**

## 📝 Build Notes

### VS Code Extension Workaround
The C# Dev Kit extension has a bug that prevents builds. Use this command:
```powershell
$env:CustomAfterMicrosoftCommonTargets = ''; dotnet build
```

Or add to your PowerShell profile for permanent fix.

## 🚀 Next Steps (Week 8)

1. **Speaker List View** (FR-11) - Browse all speakers in a table
2. **Edit Speaker from Results** - Right-click or double-click to edit existing speakers
3. **Delete Speaker** - Remove speakers with confirmation
4. **Event Selector Dropdown** - Instead of text input, use dropdown to select events
5. **Session Management** - Link speakers to specific sessions within events

## 💡 Code Quality

✅ **MVVM Architecture**: Clean separation of concerns  
✅ **Async/Await**: Non-blocking database operations  
✅ **Observable Collections**: Automatic UI updates  
✅ **Data Validation**: Required field checking  
✅ **Error Handling**: Try-catch with user-friendly messages  
✅ **Code Comments**: Well-documented logic  

---

**Status**: ✅ Add/Edit Speaker Feature Complete - Ready for Testing  
**Version**: v0.7  
**Date**: Week 7