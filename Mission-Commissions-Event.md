### Description

This feature allows users to create templates, which are essentially lists of stages for the script to execute. Each stage is defined by a mode (Mission Normal, Hard, Event Quest, Base Defense, or Item Retrieval), a stage name (e.g., 1-1, 01), and the number of sweeps. Users can create multiple templates, but only the preferred template will be loaded into the queue and executed by the script.

### Modifiers

- **Reset Daily**: If enabled, and the current time is greater than or equal to the reset time, the queue will automatically clear and repopulate with the preferred template stages. This feature activates once a day.
- **Recharge AP**: When enabled, the script will recharge AP when it's low using cafe earnings and task rewards.
- **Sweep Event Stages**: When enabled, the script will sweep event stages; otherwise, it will ignore them.

Now, let me outline the algorithm for handling Mission/Commissions/Event:

- **Queue**: This is a list of lists, where each inner list is structured like ["N", "1-1", 10], representing the mode, stage, and the number of sweeps, respectively.
- **Templates**: This is a dictionary of strings, each with corresponding values that are lists of lists.
- **PreferredTemplate**: A string and one of the keys in Templates.
- **LastRunDate**: A string to store the date like "16-10-2023".
- **ResetTime**: A string to store the user's reset time like "19:00:00".

Assume that you have a function like this:

```python
def should_reset():
    if CurrentDate != LastRunDate and CurrentTime >= ResetTime:
        LastRunDate = CurrentDate
        return True
    else:
        return False
```

Here's the process:

1. Check if AP is less than 10. If not, proceed...
2. Check if the queue is empty or (if the daily reset is enabled and `should_reset()` is True). If it is, clear the queue and import the list of stages into the queue from the preferred template in the templates dictionary.
3. Process each stage one by one until the queue is empty or you run out of AP.
4. Attempt to sweep the stage, which can result in three outcomes: success, failure, or incomplete. Success if you swept the specified number of sweeps, failure because of not finding the stage, stage not unlocked..., and incomplete if you found the stage but did not sweep the specified number of times.
5. Remove the stage from the queue if it's a success or failure.
6. In the case of incomplete, check if the AP is less than 20. This is because it might be a hard stage, and the user may have already swept it before running the script. In this case, remove it from the queue and proceed. Otherwise, subtract the number of sweeps made from the specified number. This means you ran out of AP.
7. If AP recharge is enabled, recharge AP through the cafe, tasks, club, and mailbox. Then, check if the AP is less than 10. If it's not, continue until you run out of AP.
