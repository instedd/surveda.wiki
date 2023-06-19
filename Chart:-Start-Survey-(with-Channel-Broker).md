```mermaid
flowchart TD
    START([Start Survey])
    START --> Ask.Runtime.SurveyBroker

    subgraph Ask.Runtime.SurveyBroker
        POLL([poll/0]) -- every minute --> POLL
        POLL_SURVEY[poll_survey/3]
        CHANNEL_DOWN{All required\nchannels up?}
        RETRIES[Retries N failed respondents]
        LOAD_BATCH[Load N active respondents]
        POLL --for each active survey--> CHANNEL_DOWN
        CHANNEL_DOWN --no--> POLL
        CHANNEL_DOWN --yes--> POLL_SURVEY
        POLL_SURVEY --> RETRIES
        POLL_SURVEY --> LOAD_BATCH
    end

    RETRIES --> Ask.Runtime.Session
    LOAD_BATCH --> Ask.Runtime.Session

    subgraph Ask.Runtime.Session
        SESS_CONTACT[contact_respondent/2]
    end

    SESS_CONTACT --mode=ivr--> CHBRK_SETUP
    SESS_CONTACT --mode=sms--> CHBRK_ASK

    subgraph Ask.Runtime.ChannelBroker
        CHBRK_SETUP([setup/5])
        CHBRK_ASK([ask/5])
        FREE_SLOT{channel is\nunder capacity?}
        CHBRK_SETUP-->FREE_SLOT
        CHBRK_ASK-->FREE_SLOT
        FREE_SLOT--no-->QUEUE
        FREE_SLOT--yes-->CONTACT[make contact]

        CALLBACK([callback_received/4])-->CAN_DEQUEUE{can\ndequeue?}
        QUEUE[(Queue)]-.-CAN_DEQUEUE
    
        GC([collect_garbage/2])
            --every N minutes
            -->CLEANUP[check idle contact status\nclear failed/finished contacts]
            -->CAN_DEQUEUE

        CLEANUP<-->CONTACT_STATUS[Ask.Runtime.Channel.message_inactive?/2]

        CAN_DEQUEUE--yes-->CONTACT
        CAN_DEQUEUE--no-->STOP(["stop"])

        EXPIRED{expired?}
        SCHEDULED{future\ncall?}
        EXPIRED--no-->SCHEDULED
        EXPIRED--yes-->REMOVE_CONTACT[deactivate contact]
        SCHEDULED--yes-->QUEUE
        SCHEDULED--no-->Ask.Runtime.VerboiceChannel.setup/5
        
        CONTACT--mode=ivr-->EXPIRED
        CONTACT--mode=sms-->Ask.Runtime.NuntiumChannel.ask/5
    end
```