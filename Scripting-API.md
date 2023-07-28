# Structs
## TimerData
### Description
Structure representing timer data containing various properties related to the timer's state and progress.
### Properties
<table>
  <tbody>
    <tr>
      <td>TimeElapsed</td>
      <td>The elapsed time (in seconds) since the timer started.</td>
    </tr>
    <tr>
      <td>TimeRemaining</td>
      <td>The remaining time (in seconds) until the timer completes its duration.</td>
    </tr>
    <tr>
      <td>RatioElapsed</td>
      <td>The ratio of elapsed time to the total duration (expressed as a fraction between 0 and 1).</td>
    </tr>
    <tr>
      <td>RatioRemaining</td>
      <td>The ratio of remaining time to the total duration (expressed as a fraction between 0 and 1).</td>
    </tr>
    <tr>
      <td>WorldTime</td>
      <td>The current world time (in seconds) when the TimerData is updated.</td>
    </tr>
    <tr>
      <td>FinishTime</td>
      <td>The expected time (in seconds) when the timer will finish its duration.</td>
    </tr>
    <tr>
      <td>TimeDelta</td>
      <td>The time interval (in seconds) between the last update and the current update of the TimerData.</td>
    </tr>
  </tbody>
</table>

***

# Classes
## TimerEvent
### Description
A class representing an event associated with a specific time during the execution of a Timer.
### Properties
<table>
  <tbody>
    <tr>
      <td>KeyTime</td>
      <td>The time (in seconds) when this event should be triggered during the Timer's execution.</td>
    </tr>
    <tr>
      <td>KeyEvent</td>
      <td>The UnityEvent that will be invoked when the associated time is reached during the Timer's execution.</td>
    </tr>
  </tbody>
</table>

### Private Properties
<table>
  <tbody>
    <tr>
      <td>isCalled</td>
      <td>A flag indicating whether the event has already been called during the current Timer execution.</td>
    </tr>
  </tbody>
</table>

### Public Methods
<table>
  <tbody>
    <tr>
      <td>IsCalled</td>
      <td>Checks if the event has been called during the current Timer execution.</td>
    </tr>
    <tr>
      <td>CallEvent</td>
      <td>Calls the associated UnityEvent, triggering the event's actions with the given TimerData.</td>
    </tr>
    <tr>
      <td>Reset</td>
      <td>Resets the state of the TimerEvent, allowing it to be called again in future Timer executions.</td>
    </tr>
  </tbody>
</table>

## Timer
### Description
### Properties
<table>
  <tbody>
    <tr>
      <td>Duration</td>
      <td>The total duration (in seconds) of the timer.</td>
    </tr>
    <tr>
      <td>IsLooped</td>
      <td>A flag indicating whether the timer should be looped/restarted after it completes.</td>
    </tr>
    <tr>
      <td>IsCompleted</td>
      <td>A flag indicating whether the timer has completed its duration.</td>
    </tr>
    <tr>
      <td>IsRunning</td>
      <td>A flag indicating whether the timer is currently running.</td>
    </tr>
    <tr>
      <td>UsesRealTime </td>
      <td>A flag indicating whether the timer uses real-time or game-time. Real-time is unaffected by changes to the timescale of the game (e.g., pausing, slow-mo), while game-time is affected by these changes.</td>
    </tr>
  </tbody>
</table>

### Private Properties
<table>
  <tbody>
    <tr>
      <td>startTime</td>
      <td>The time (in seconds) when the timer started or was last resumed.</td>
    </tr>
    <tr>
      <td>lastUpdatedTime</td>
      <td>The time (in seconds) when the TimerData was last updated or when the timer was last resumed.</td>
    </tr>
    <tr>
      <td>timeBeforeStop</td>
      <td>The time (in seconds) when the timer was stopped. Null if the timer is not stopped.</td>
    </tr>
    <tr>
      <td>timeBeforePause</td>
      <td>The time (in seconds) when the timer was paused. Null if the timer is not paused.</td>
    </tr>
    <tr>
      <td>onFinish</td>
      <td>The UnityEvent invoked when the timer completes its duration.</td>
    </tr>
    <tr>
      <td>onUpdate</td>
      <td>The UnityEvent<TimerData> invoked each frame with updated TimerData during the timer's execution.</td>
    </tr>
    <tr>
      <td>timerEvents</td>
      <td>List of TimerEvents representing events to be triggered during the timer's execution.</td>
    </tr>
  </tbody>
</table>

### Public Methods
<table>
  <tbody>
    <tr>
      <td>Timer</td>
      <td>Constructor for the Timer class that initializes the timer with the provided parameters.</td>
    </tr>
    <tr>
      <td>Stop</td>
      <td>Stops the timer's execution. If the timer is already finished, it has no effect.</td>
    </tr>
    <tr>
      <td>Pause</td>
      <td>Pauses the timer's execution. If the timer is already paused or finished, it has no effect.</td>
    </tr>
    <tr>
      <td>Resume</td>
      <td>Resumes the timer's execution if it was previously paused. If the timer is not paused or finished, it has no effect.</td>
    </tr>
    <tr>
      <td>AddEvent</td>
      <td>description</td>
    </tr>
    <tr>
      <td>AddEvents</td>
      <td>Adds a TimerEvent to the list of events associated with the timer.</td>
    </tr>
    <tr>
      <td>AddEvents</td>
      <td>Adds a list of TimerEvents to the existing list of events associated with the timer.</td>
    </tr>
    <tr>
      <td>GetTimeElapsed</td>
      <td>Returns the elapsed time (in seconds) since the timer started. If the timer has finished or the world time exceeds the finish time, it returns the total duration of the timer to prevent negative values.</td>
    </tr>
    <tr>
      <td>GetTimeRemaining</td>
      <td>Returns the remaining time (in seconds) until the timer completes its duration.</td>
    </tr>
    <tr>
      <td>GetRatio</td>
      <td>Returns the ratio of elapsed time to the total duration (as a fraction between 0 and 1). Optionally, the ratio can be returned as a percentage if 'inPercentage' is true.</td>
    </tr>
    <tr>
      <td>GetRatioRemaining</td>
      <td>Returns the ratio of remaining time to the total duration (as a fraction between 0 and 1). Optionally, the ratio can be returned as a percentage if 'inPercentage' is true.</td>
    </tr>
    <tr>
      <td>GetWorldTime</td>
      <td>Returns the current world time (in seconds) based on whether the timer uses real-time or game-time.</td>
    </tr>
    <tr>
      <td>GetFinishTime</td>
      <td>Returns the expected time (in seconds) when the timer will finish its duration.</td>
    </tr>
    <tr>
      <td>GetTimeDelta</td>
      <td>Returns the time interval (in seconds) between the last update and the current update of the TimerData.</td>
    </tr>
    <tr>
      <td>Update</td>
      <td>Updates the timer's state and executes associated events. This method should be called each frame to keep the timer active and to trigger events at the appropriate times.</td>
    </tr>
  </tbody>
</table>