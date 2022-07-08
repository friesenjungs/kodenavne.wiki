# Server Events (callable by client)
| Event | Data (key: value) | Callback |
| --- | --- | --- |
| connect | | |
| disconnect | | |
| set username | <ul><li>username: String</li></ul> | bool |
| join | <ul><li>room_code: String</li></ul> | bool |
| set setting | <ul><li>board_size: {"x": int, "y": int}</li><li>random: bool</li><li>lang: String</li></ul> | bool |
| set team | <ul><li>team: int</li><li>role: String ("Operative"/"Spymaster")</li></ul> | bool |
| start game | | |
| performed operative action | <ul><li>cards: JSON</li></ul> | |
| performed spymaster action | <ul><li>hint: String</li><li>amount: int</li></ul> | |

# Client Events (callable by server)
| Event | Data (key: value) | Callback |
| --- | --- | --- |
| connect | | |
| disconnect | | |
| server message | <ul><li>message: String</li></ul> | |
| start game | | |
| show players | <ul><li>players: JSON</li></ul> | |
| show settings | <ul><li>settings: JSON</li></ul> | |
| show spymaster hint | <ul><li>hint: String</li><li>amount: int</li></ul> | |
| perform operative action | | |
| perform spymaster action | | |
| end game | <ul><li>winner_team: int</li></ul> | |