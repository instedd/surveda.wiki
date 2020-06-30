To filter respondents you can use some expressions in the form of `field1:value1 field2:value2`. You can mention as many conditions as needed. Respondents that match _all_ the conditions will be shown as result.

You can filter by

- **disposition**
  - Eg: `disposition:started`
  - Eg: `disposition:rejected`
  - Eg: `disposition:refused`
  - Eg: `disposition:partial`
  - Eg: `disposition:"interim partial"` <sup>[1](#f1)</sup>
  - Eg: `disposition:ineligible`
  - Eg: `disposition:completed`
  - Eg: `disposition:breakoff`
- **mode**
  - Eg: `mode:sms`
  - Eg: `mode:ivr`
  - Eg: `mode:"mobile web"`<sup>[1](#f1)</sup>
- **since**
  - Eg: `since:2020-03-01` to show respondents updated since the given date in YYYY-MM-DD format.
  - Eg: `since:"2020-03-01 15:00"` to show respondents updated since the given date in YYYY-MM-DD HH:MM format. <sup>[1](#f1)</sup>
- **status**
  - Eg: `status:pending`
  - Eg: `status:active`
  - Eg: `status:completed`
  - Eg: `status:failed`
  - Eg: `status:rejected`
  - Eg: `status:cancelled`

---

<small>
<a name="f1"><sup>1</sup> Quotes are needed because the value has a space.</a>
</small>