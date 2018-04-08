``` 
{{#StreamStatus.Online}}
 Игра на стриме: {{ StreamStatus.Game }}, Стрим идёт {{ GetStreamDuration }}, зрителей - {{ StreamStatus.Viewers }}
{{/StreamStatus.Online}}

{{^StreamStatus.Online}} Стрим оффлайн {{/StreamStatus.Online}}
```