Add `eventPayload` to your CX3A config.
```js
/* config/config.js MMM-CalendarExt3Agenda config */
eventPayload: (payload) => {
	if (!Array.isArray(payload) || payload.length === 0) return payload
	for (const ev of payload) {
		if (ev.fullDayEvent === true) {
			const newStartDate = new Date(+ev.startDate).setHours(0, 0, 0, 0)
			ev.startDate = String(new Date(newStartDate).getTime())
			ev.endDate = new Date(new Date(newStartDate).getTime()).setHours(23, 59, 59, 999)
			ev.fullDayEvent = false
		}
	}
	return payload
},
```
It will show;

**BEFORE**

<img width="625" alt="image" src="https://github.com/user-attachments/assets/9fcd32d9-b2a3-4f95-85cb-b02af38b1383">


**AFTER**

<img width="625" alt="image" src="https://github.com/user-attachments/assets/63df3059-fee5-4da6-8ae2-265ff1d34263">

