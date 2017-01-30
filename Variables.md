### Chat

|  Variable        |             Contenido                               |         TIPO         |
|------------------|-----------------------------------------------------|----------------------|
|id                | id del chat                                         |   entero (*int*).    |
|titulo            |título del usuario                                   |   cadena (*string*). |
|nombre            | nombre de usuario del usuario                       |   cadena (*string*). |
|apellido          | apellido(lastname) del usuario                      |   cadena (*string*). |
|usuario           | nombre de usuario del usuario                       |   cadena (*string*). |
|tipo              | tipo de chat(private, channel, supergroup, group)   |   cadena (*string*). |


<p align="center"> <b>Mensajes</b> </p>
------

**Variable `msg`**: Datos del mensaje<br>
**Tipo**: Diccionario (contiene subíndices).

--------------------------------------------------------------------------
|  VARIABLE |             CONTENIDO               |         TIPO         |
|-----------|-------------------------------------|----------------------|
|msg.texto  | mensaje del usuario                 |   cadena (*string*). |
|msg.id     | id del mensaje                      |   entero (*int*).    |
|msg.fecha  | fecha en el que se envió el mensaje |   entero (*int*).    |
|msg.capcion| texto en multimedia                 |   cadena (*string*). |
|msg.chat   | contenido del [chat](https://github.com/lenguaje-latino/LatGram/wiki/Variables/#chat)| diccionario(json) |


----------------------------------------------------------------------------
|  Variable      |             Contenido             |         TIPO         |
|----------------|-----------------------------------|----------------------|
|msg.de.id       | id del usuario                    |   entero (*int*).    |
|msg.de.nombre   | nombre del usuario                |   cadena (*string*). |
|msg.de.usuario  | nombre de usuario del usuario     |   cadena (*string*). |
|msg.de.apellido | apellido(lastname) del usuario    |   cadena (*string*). |
-------------------------------------------------------------------------------------------------
|  Variable        |             Contenido                               |         TIPO         |
|------------------|-----------------------------------------------------|----------------------|
|msg.chat.id       | id del chat                                         |   entero (*int*).    |
|msg.chat.titulo   | título del usuario                                  |   cadena (*string*). |
|msg.chat.nombre   | nombre de usuario del usuario                       |   cadena (*string*). |
|msg.chat.apellido | apellido(lastname) del usuario                      |   cadena (*string*). |
|msg.chat.usuario  | nombre de usuario del usuario                       |   cadena (*string*). |
|msg.chat.tipo     | tipo de chat(private, channel, supergroup, group)   |   cadena (*string*). |
--------------------------------------------------------------------------------------------------
| Variable              | Contenido                                | TIPO                 |
|-----------------------|------------------------------------------|----------------------|
| msg.agregado.id       | id del usuario agregado.                 | entero (*int*).    |
| msg.agregado.nombre   | nombre del usuario agregado.             | cadena (*string*). |
| msg.agregado.usuario  | nombre de usuario del usuario agregado.  | cadena (*string*). |
| msg.agregado.apellido | apellido(lastname) del usuario agregado. | cadena (*string*). |
-----------------------------------------------------------------------------------------
| Variable              | Contenido                                | TIPO               |
|-----------------------|------------------------------------------|--------------------|
| msg.reenviado.id      | id del mensaje reenviado.                | entero (*int*).    |
| msg.reenviado.fecha   | fecha del mensajes reenviado.            | cadena (*string*). |

			"reenviado": {
				"chat": {
					"tipo": msj.forward_from_chat.type,
					"titulo": msj.forward_from_chat.title,
					"id": msj.forward_from_chat.id,
					"usuario": msj.forward_from_chat.username
				},
				"de": {
					"usuario": msj.forward_from.username,
					"apellido": msj.forward_from.last_name,
					"id": msj.forward_from.id,
					"nombre": msj.forward_from.first_name
				}
			},





			"eliminado": {
				"id": msj.left_chat_member.id,
				"usuario": msj.left_chat_member.username,
				"nombre": msj.left_chat_member.first_name,
				"apellido": msj.left_chat_member.last_name
			},
			"video": {
				"duracion": msj.video.duration,
				"id": msj.video.file_id,
				"peso": msj.video.file_size,
				"anchura": msj.video.width,
				"altura": msj.video.height,
				"thumb": {
					"id": msj.video.thumb.file_id,
					"peso": msj.video.thumb.file_size,
					"anchura": msj.video.thumb.width,
					"altura": msj.video.thumb.height
				}
			},
			"sticker": {
				"anchura": msj.sticker.width,
				"altura": msj.sticker.height,
				"emoji": msj.sticker.emoji,
				"thumb": {
					"id": msj.sticker.thumb.file_id,
					"peso": msj.sticker.thumb.file_size,
					"anchura": msj.sticker.thumb.width,
					"altura": msj.sticker.thumb.height
				},
				"id": msj.sticker.file_id,
				"peso": msj.sticker.file_size
			}
		}

		si msj.photo
			msg.foto = []
			desde (i=0;i<msj.photo;i++)
				si msj.photo[i].file_path
					lista.agregar(msg.foto, {
						"id": msj.photo[i].file_id,
						"peso": msj.photo[i].file_size,
						"path": msj.photo[i].file_path,
						"anchura": msj.photo[i].width,
						"altura": msj.photo[i].height
					})
				sino
					lista.agregar(msg.foto, {
						"id": msj.photo[i].file_id,
						"peso": msj.photo[i].file_size,
						"anchura": msj.photo[i].width,
						"altura": msj.photo[i].height
					})
				fin
			fin
		fin

		resp = msj.reply_to_message
		global respuesta = {
			"texto": resp.text,
			"fecha": resp.date,
			"id": resp.message_id,
			"chat": {
				"tipo": resp.chat.type,
				"id": resp.chat.id,
				"usuario": resp.chat.username,
				"nombre": resp.chat.first_name,
				"apellido": resp.chat.last_name
			},
			"sticker": {
				"thumb": {
					"id": resp.sticker.thumb.file_id,
					"peso": resp.sticker.thumb.file_size,
					"anchura": resp.sticker.thumb.width,
					"altura": resp.sticker.thumb.height
				},
				"id": resp.sticker.file_id,
				"peso": resp.sticker.file_size,
				"emoji": resp.sticker.emoji,
				"anchura": resp.sticker.width,
				"altura": resp.sticker.height
			},
			"voz": {
				"duracion": resp.voice.duration,
				"formato": resp.voice.mime_type,
				"id": resp.voice.file_id,
				"peso": resp.voice.file_size
			},
			"archivo": {
				"nombre": resp.document.file_name,
				"formato": resp.document.mime_type,
				"id": resp.document.file_id,
				"peso": resp.document.file_size
			},
			"de": {
				"id": resp.from.id,
				"usuario": resp.from.username,
				"nombre": resp.from.first_name,
				"apellido": resp.from.last_name
			}
		}
		si resp.photo
			respuesta.foto = []
			desde (i=0;i<resp.photo;i++)
				si resp.photo[i].file_path
					lista.agregar(respuesta.foto, {
						"id": resp.photo[i].file_id,
						"peso": resp.photo[i].file_size,
						"path": resp.photo[i].file_path,
						"anchura": resp.photo[i].width,
						"altura": resp.photo[i].height
					})
				sino
					lista.agregar(respuesta.foto, {
						"id": resp.photo[i].file_id,
						"peso": resp.photo[i].file_size,
						"anchura": resp.photo[i].width,
						"altura": resp.photo[i].height
					})
				fin
			fin
		fin
	fin

	si cinline
		global cinline = {
			"id": cinline.id,
			"texto": cinline.query,
			"offset": cinline.offset,
			"de": {
				"id": cinline.from.id,
				"nombre": cinline.from.first_name,
				"apellido": cinline.from.last_name,
				"usuario": cinline.from.username
			},
			"chat": {
				"id": cinline.chat.id,
				"nombre": cinline.chat.first_name,
				"apellido": cinline.chat.last_name,
				"usuario": cinline.chat.username
			}
		}
	fin

	si cb
		global cb = {
			"id": cb.id,
			"chat_instancia": cb.chat_instance,
			"datos": cb.data,
			"de": {
				"id": cb.from.id,
				"usuario": cb.from.username,
				"nombre": cb.from.first_name
			},
			"msg": {
				"id": cb.message.message_id,
				"fecha": cb.message.date,
				"chat": {
					"tipo": cb.message.chat.type,
					"id": cb.message.chat.id,
					"usuario": cb.message.chat.username,
					"nombre": cb.message.chat.first_name
				},
				"de": {
					"id": cb.message.from.id,
					"usuario": cb.message.from.username,
					"nombre": cb.message.from.first_name
				},
				"sticker": {
					"id": cb.message.sticker.file_id,
					"thumb": {
						"id": cb.message.sticker.thumb.file_id,
						"peso": cb.message.sticker.thumb.file_size,
						"anchura": cb.message.sticker.thumb.width,
						"altura": cb.message.sticker.thumb.height
					},
					"peso": cb.message.sticker.file_size,
					"emoji": cb.message.sticker.emoji,
					"anchura": cb.message.sticker.width,
					"altura": cb.message.sticker.height
				},
				"respuesta": {
					"texto": cb.message.reply_to_message.text,
					"fecha": cb.message.reply_to_message.date,
					"id": cb.message.reply_to_message.message_id,
					"chat": {
						"tipo": cb.message.reply_to_message.chat.type,
						"id": cb.message.reply_to_message.chat.id,
						"usuario": cb.message.reply_to_message.chat.username,
						"nombre": cb.message.reply_to_message.chat.first_name
					},
					"de": {
						"id": cb.message.reply_to_message.from.id,
						"usuario": cb.message.reply_to_message.from.username,
						"nombre": cb.message.reply_to_message.from.first_name
					}
				}
			}
		}