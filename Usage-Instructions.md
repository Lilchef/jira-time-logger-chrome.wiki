The Jira Time Logger is fairly self explanatory but here's a run-down of what you can do with it.

## Configuring ##
* `JIRA URL` should be the full URL to your JIRA install, e.g. `https://mycompany.atlassian.net`
* `Username` and `password` are your JIRA username and password
* `Subtask types to exclude` allows you to prevent the given subtask types from being listed in the `Type of work` field on the main screen. These are comma-separated and must be spelled correctly (case-sensitive). If you're not sure what to do with this just leave it as it is

## JTL fields ##
### Time ###
The `Time` field will count up the minutes since the app was started / since the last point time was logged.

You can click the auto-increment time to override it. If you do so the time you enter must be in the JIRA time format, e.g. `1h 1m`. If you change your mind you can click `Cancel` to the right to go back to the auto-increment time.

If you manually log less than the auto-increment time then it will go down to the difference. This allows you to split time between tasks if you forgot to log it earlier.

You can reset the auto-increment time back to zero without logging it by clicking the `Reset` button to the right of it. The time lost will be logged in the activity log at the bottom of the app so if you reset by accident you can always copy it into the manual time entry field.

### Type of work ###
The `Type of work` field will always list 'Main Issue` plus any subtask types in your JIRA system.

`Main Issue` will log work against the ticket itself, selecting any other type will look for a subtask of the main ticket of that type and log the time against that instead. If one does not exist it will create one. If you enter a subtask as the `Main issue key` JTL will go up to the parent issue then look for an appropriate subtask from there as JIRA does not allow subtasks of subtasks.

### Main issue key ###
The JIRA issue key, e.g. `ABC-123`.

### Resolve/close issue/subtask ###
If this is checked, after time has been logged, JTL will attempt to resolve the main ticket or close the subtask ticket (depending on what `Type of work` is set to)

### Description of work ###
An optional description to go onto the work log. This does *not* add a comment to the ticket.

## Buttons and features ##
### Reset form ###
By default, once you have logged some time, JTL will perform a 'soft' reset - leaving `Type of work` and `Resolve/close issue/subtask` alone. This is to save time when you have to work through several of the same type of work in a row. To perform a full reset of the form click `Reset form`.

### Logged total ###
This shows how much time you have logged so far. You can reset it by clicking `Reset` to the right of it. Also, if you reset the auto-increment time after 10 or more hours have gone by (suggesting it's a new day) JTL will offer to reset the logged total then.

The `+Unlogged` section is just for convenience and shows the auto-increment time again then how much that plus the logged total comes to.

### Activity log ###
This shows actions you have performed with JTL such as logging and resetting time. You can hover over an entry to see when it was added.

Issue numbers in the logs can be clicked to quickly enter then into the `Main issue key` field.

### Reconfigure ###
This will take you back to the Configuration screen.

### Report bug ###
If you find any issues with JTL you can click this and it will prompt you to send me an email about it.

## Troubleshooting ##
### "When I fill in the configuration and click Submit it just reloads the Configuration page" ###
This likely means that there is something wrong with your configuration. If JTL can't contact your JIRA install it will send you back to the Configuration screen. Carefully check your credentials then try again.