```
{{ #CurrentSong }}
	{{ #IsPlaying }} Играет {{ Title }} длительностью {{ Duration }}, заказал {{User}}  {{ /IsPlaying }} 
	{{ ^IsPlaying }} Плейлист пуст{{ /IsPlaying }} 
{{ /CurrentSong}}
```