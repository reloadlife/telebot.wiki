# Audio

- Audio represents an audio file to be treated as music by the Telegram clients.

<a href="https://core.telegram.org/bots/api#audio">Telegram Documentation</a>

### Structure

> this type Implements:
> - [`TType`](/TType)
> - [`IFile`](/IFile)
> - [`Sendable`](/Sendable)

```go
package telebot

type Audio struct {
	FileID       string
	FileUniqueID string
	Duration     int
	Performer    string
	Title        string
	FileName     string
	MimeType     string
	FileSize     int64
	Thumbnail    *PhotoSize
}

```

### Fields

| Field          | Type         | Description                                                                                                                         |
|----------------|--------------|-------------------------------------------------------------------------------------------------------------------------------------|
| `FileID`       | `string`     | The identifier for this file, used for downloading or reusing the file.                                                             |
| `FileUniqueID` | `string`     | The unique identifier for this file, supposed to be the same over time and for different bots. Cannot be used to download or reuse. |
| `Duration`     | `int`        | The duration of the audio in seconds as defined by the sender.                                                                      |
| `Performer`    | `string`     | The performer of the audio as defined by the sender or by audio tags.                                                               |
| `Title`        | `string`     | The title of the audio as defined by the sender or by audio tags.                                                                   |
| `FileName`     | `string`     | The original filename as defined by the sender.                                                                                     |
| `MimeType`     | `string`     | The MIME type of the file as defined by the sender.                                                                                 |
| `Size`         | `int64`      | The file size in bytes.                                                                                                             |
| `Thumbnail`    | `*PhotoSize` | The thumbnail of the album cover to which the music file belongs.                                                                   |

## Functions

> ```
> SendAudio(Recipient, File, ...options) (Message, error) {}
> ```

#### Panics

- bad caption
- invalid option provided

#### Available Options

| Field                  | Type                                       | Description                                                                                       |
|------------------------|--------------------------------------------|---------------------------------------------------------------------------------------------------|
| `ThreadMessageID`      | *[ThreadMessageID](/ThreadMessageID)       | ThreadMessageID should be provided as a pointer (to send a message in a Telegram Thread (Forum)   |
| `Caption`              | `string`                                   | Caption                                                                                           |
| `ParseMode`            | [ParseMode](/ParseMode)                    | ParseMode of the Caption                                                                          |
| `[]Entity` or `Entity` | [Entity](/Entity)                          | List of special entities that appear in the caption, which can be specified instead of parse_mode |
| `ReplyMarkup`          | [ReplyMarkup](/ReplyMarkup)                | InlineKeyboardMarkup or ReplyKeyboardMarkup or ReplyKeyboardRemove or ForceReply                  |
| `ReplyParameters`      | [ReplyParameters](/ReplyParameters)        | Additional interface options for replies                                                          |
| `Duration`             | `go:time.Duration`                         | Duration of the animation in seconds                                                              |
| `Performer`            | [Performer](/Performer)                    | Performer of the audio                                                                            |  
| `Title`                | [Title](/Title)                            | Title of the audio                                                                                |
| `Thumbnail`            | *[File](/File)                             | Thumbnail of the animation                                                                        |
| `Silent`               | [DisableNotification](/SendOptions#Silent) | Sends the message silently. Users will receive a notification with no sound.                      |
| `Protected`            | [Protected](SendOptions#Protected)         | Protected Content                                                                                 |
