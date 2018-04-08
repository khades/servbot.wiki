```
{{ #AddSongRequest }}
	{{ #Offline }} Стрим оффлайн {{ /Offline }} 
	{{ #PlaylistIsFull }} Плейлист заполнен {{ /PlaylistIsFull }}
	{{ #AlreadyInPlaylist }} Трек уже в плейлисте{{ /AlreadyInPlaylist }}
	{{ #TooManyRequests }} Слишком много запросов для одного пользователя {{ /TooManyRequests }}
	{{ #InvalidLink }} Неверная ссылка {{ /InvalidLink }}
	{{ #NothingFound }} Трек не найден {{ /NothingFound }}
	{{ #InternalError }} Внутренняя ошибка {{ /InternalError }}
	{{ #TooLong }} Трек слишком длинный {{ /TooLong }} 
	{{ #TooLittleViews }} Слишком мало просмотров {{ /TooLittleViews }}
	{{ #MoreDislikes }} Дизлайков больше чем лайков {{ /MoreDislikes }}
	{{ #Success }}  Трек {{ Title }} длительностью {{ LengthStr }} добавлен {{ /Success }}
{{ /AddSongRequest}}
```