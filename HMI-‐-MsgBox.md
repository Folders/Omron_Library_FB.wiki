# MessageBox (S_MsgBox)

The **MessageBox system** provides a standardized way to display pop-up messages in the HMI and retrieve the user response.

It supports:
- Different button combinations (OK, Yes/No, etc.)
- Different icons (Info, Warning, Error, Success…)
- Dynamic text from language resources
- Dynamic variables inside messages
- User response handling through events


# Installation

To use the MessageBox system in a project, two elements must be added.

## 1. Copy the global subroutine

Copy the global script:

```
S_MsgBox
```

This script contains:
- The **Show() function**
- The **MessageBox event system**
- Enumerations for icons and buttons
- The **Response event** used to capture user input.


## 2. Copy the popup page

Copy the HMI popup page:

```
MessageBox
```

This page contains the graphical interface of the message box.

It is automatically controlled by the `S_MsgBox` global subroutine.



# Show Function

The main function used to display a MessageBox is:

```vb
Public Sub Show(text As String, caption As String, icon As eIcon, buttons As eButtons, iconWindows As Object)
    _Show(text, caption, icon, buttons, iconWindows)
End Sub
```

## Parameters

| Parameter | Description |
|---|---|
| text | Text displayed inside the message box |
| caption | Title of the popup window |
| icon | One of the MessageBoxIcon values specifying the icon displayed |
| buttons | One of the MessageBoxButtons values specifying which buttons appear |
| iconWindows | Optional window icon (image resource name) |

### Example

```vb
Call S_MsgBox.Show("Process completed", "Information", S_MsgBox.eIcon.Info, S_MsgBox.eButtons.OK)
```



# Examples

The project includes several examples demonstrating different MessageBox usages.



## 1. Static MessageBox

A classic MessageBox using static values or global variables.

```vb
Sub StaticMsgBox

    ' Get button choice using Enum number
    Dim buttons As S_MsgBox.eButtons
    buttons = CType(IndButton, S_MsgBox.eButtons)
        
    ' Get category choice using Enum number
    Dim category As S_MsgBox.eIcon
    category = CType(IndCategory, S_MsgBox.eIcon)
    
    Dim iconRessource As String
    iconRessource = GetRessourceIcon(IndIcon)
    
    ' Call message box
    Call S_MsgBox.Show(MsgMessage, MsgCaption, category, buttons, iconRessource)

End Sub
```

With this configuration:
![Configuration](https://github.com/Folders/Omron_Library_FB/blob/master/Documents/images/msgbox/msgboxParameter.png)

The message box will be like this:
![Popup box](https://github.com/Folders/Omron_Library_FB/blob/master/Documents/images/msgbox/msgboxPopup.png)


## 2. Dynamic MessageBox (Language Resource)

The text is retrieved from the HMI language resources.

```vb
Sub DynamicMsgBox

    ' Get resource text from the current HMI language
    Dim txt As String
    txt = GetResourceString(MsgRessource)
    
    ' Call message box
    Call S_MsgBox.Show(txt, "Dynamic text", S_MsgBox.eButtons.OK)

End Sub
```

### Resource Behavior

`GetResourceString()`:
- Retrieves the text for the **current HMI language**
- If the text is missing, the **default language** is automatically used.


## 3. Dynamic MessageBox with Variables

Resource text can contain **placeholders** that are replaced at runtime.

### Example Resource

```
Recipe "{name}" has been successfully loaded from the database.
```

### Example Code

```vb
Sub DynamicWithVariableMsgBox

    ' Get resource text from the HMI current language
    Dim txt As String
    txt = GetResourceString("OBJ_Rcp_LoadDone_Recipe").Replace("{name}", MsgName)
    
    ' Call message box
    Call S_MsgBox.Show(txt, "Dynamic with variable text", S_MsgBox.eButtons.OK)

End Sub
```



## 4. Handling the User Response

In many cases, the button pressed by the user must trigger another action.

The MessageBox system provides the **Response event** for this purpose.



### Register the Response Handler

```vb
Sub ReturnMsgBox()

    ' Register the handler used to process the user's response
    RemoveHandler S_MsgBox.Response, AddressOf _ReturnMsgBox
    AddHandler S_MsgBox.Response, AddressOf _ReturnMsgBox

    Call S_MsgBox.Show("Press a button !", "Return action", S_Msgbox.eIcon.Info, S_MsgBox.eButtons.YesNoCancel)

End Sub
```

### Why RemoveHandler first?

Each call to `AddHandler` adds a **new event subscription**.

Without removing the handler first, the same function could be executed multiple times.

Example problem:

```
AddHandler
AddHandler
AddHandler
```

→ The handler executes **3 times**.

Using:

```
RemoveHandler
AddHandler
```

guarantees **only one active subscription**.


## Handling the Result

```vb
Sub _ReturnMsgBox(button As S_MsgBox.eResult)

    ' Unregister the handler
    RemoveHandler S_MsgBox.Response, AddressOf _ReturnMsgBox

    ' Store the selected button
    MsgReturn = button.ToString()

    ' Example feedback
    Dim txt As String = "The button pressed is: " & button.ToString()

    Call S_MsgBox.Show(txt, "Return action", S_Msgbox.eIcon.Success, S_MsgBox.eButtons.OK)

End Sub
```

Example decision logic:

```vb
Select Case button
    Case S_MsgBox.eResult.Yes
        ' Start action
    Case S_MsgBox.eResult.No
        ' Cancel action
End Select
```

---

# Summary

The MessageBox system provides:

- Standardized pop-up messages
- Multi-language support
- Dynamic text and variables
- Event-based user response handling
- Flexible button and icon configurations

It allows creating **clean and reusable HMI interaction dialogs** across the entire project.