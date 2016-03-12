```csharp
public override void PrepareForSegue(UIStoryboardSegue segue, NSObject sender)
{
    base.PrepareForSegue(segue, sender);
    // set the View Controller that’s powering the screen we’re
    // transitioning to
    var callHistoryContoller = segue.DestinationViewController as CallHistoryController;
    //set the Table View Controller’s list of phone numbers to the
    // list of dialed phone numbers
    if (callHistoryContoller != null)
    {
        callHistoryContoller.PhoneNumbers = PhoneNumbers;
    }
}
```