The following diagram aims to illustrate the expected process for scheduling calls in surveda.

```mermaid

    sequenceDiagram
    box Survey Broker
        participant R.T1
    end
    box Channel Broker
        participant R.T2
    end
    box External channel
        participant R.T3
    end
    R.T1 ->>R.T2: Please queue this respondent
    R.T2 ->>R.T3: Please contact this respondent
    R.T3 ->>R.T1: Attempted! at x time
    R.T1 --> R.T3: New step
    R.T3 ->>R.T1: Attempted! at x time, respondent timed out
    loop Has a repeat
        R.T1->>R.T2: Please queue this respondent in [delay-time]
        R.T2 ->>R.T3: Please contact this respondent
        R.T3 ->>R.T1: Contacted! at x time
    end
    
```
    