```mermaid
flowchart TD
    START([Start Survey])
    START --> Ask.Runtime.SurveyBroker

    subgraph Ask.Runtime.SurveyBroker
        POLL([poll/0]) -- every minute --> POLL
        POLL_SURVEY[poll_survey/3]
        CHANNEL_DOWN{Channel down?}
        LOAD_BATCH[Load batch of N respondents]
        POLL --> CHANNEL_DOWN
        CHANNEL_DOWN --yes--> POLL
        CHANNEL_DOWN --no--> POLL_SURVEY --> LOAD_BATCH
    end

    LOAD_BATCH --> Ask.Runtime.Session

    subgraph Ask.Runtime.Session
        SESS_CONTACT[contact_respondent/2]
    end

    SESS_CONTACT --mode=ivr--> CHBRK_SETUP
    SESS_CONTACT --mode=sms--> CHBRK_ASK

    subgraph Ask.Runtime.ChannelBroker
        CHBRK_SETUP([setup/5])
        CHBRK_ASK([ask/5])
        CHBRK_SETUP-->CAN_UNQUEUE{free slot?}
        CHBRK_ASK-->CAN_UNQUEUE{free slot?}
        ENQUEUE[Push to queue]

        CAN_UNQUEUE--no-->ENQUEUE
        CAN_UNQUEUE--yes mode=ivr-->Ask.Runtime.VerboiceChannel.setup/5
        CAN_UNQUEUE--yes mode=sms-->Ask.Runtime.NuntiumChannel.ask/5

        CALLBACK([callback_received/4])-->CAN_UNQUEUE
    end
```