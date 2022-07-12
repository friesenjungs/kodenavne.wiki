# Server Events (callable by client)
| Event | Data (key: value) | Callback |
| --- | --- | --- |
| connect | - | - |
| disconnect | - | - |
| join | <ul><li>room_code: String (6-digit code)</li></ul> | - |
| set username | <ul><li>username: String</li></ul> | bool (successful) |
| set setting | <ul><li>board_size: {"x": int, "y": int}</li><li>random: bool</li><li>lang: String ("en", "de")</li></ul> | bool (successful) |
| set team | <ul><li>team: int</li><li>role: String ("Operative", "Spymaster")</li></ul> | - |
| start game | - | bool (successful) |
| performed operative action | <ul><li>id: int</li></ul> | bool (successful), bool (end turn) |
| performed spymaster action | <ul><li>hint: String</li><li>amount: int</li></ul> | bool (successful) |

# Client Events (callable by server)
| Event | Data (key: value) |
| --- | --- |
| connect | - |
| disconnect | - |
| show toast | <ul><li>title: String</li><li>message: String</li><li>icon: String</li><li>time: String</li></ul> |
| show game status | <ul><li>message: String</li></ul> |
| show settings | <ul><li>board_size: {"x": int, "y": int}</li><li>random: bool</li><li>lang: String ("en", "de")</li></ul> |
| show players | <ul><li>players: JSON</li></ul> |
| show cards | <ul><li>cards: JSON</li></ul> |
| start game | <ul><li>board_size: {"x": int, "y": int}</li></ul> |
| perform operative action | - |
| perform spymaster action | - |
| end game | <ul><li>winner_team: int</li><li>looser_team: int</li></ul> |