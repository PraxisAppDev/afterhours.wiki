**The main goals of the socket API are (in this order):**
- Minimize time spent programming the application
- Minimize latency to the end user (changes made should propagate as fast as possible)
- Minimize the load on the server side

**The main ways that we can achieve these goals are:**
- Reuse connections where possible to avoid the latency associated with setting up new connections, as long as the size of the data being sent is not large
- Use language or database level mechanisms to track listeners when possible instead of making our own
- Stick with data formats everyone on the team can be expected to know about

**Potential (but minor) disadvantages of the below approach:**
- Our OpenAPI docs will not allow making requests through the websocket handler directly as they do for other regular handlers, mostly because OpenAPI doesn’t really support any non-janky forms of duplex async communication. There aren’t many ways around this. That said, the OpenAPI spec will mention a websocket endpoint with some version of this document embedded or linked, so very little is lost.
	- We can also still use Pydantic on the server side and Dart on the client side to create data models.

## Data Structures
- It is important that we use the secure websocket protocol (`wss://`).
- All data sent across the socket must be a valid JSON object. It should ideally be possible to display this data directly without making more requests.
- Most messages sent through the socket has the following fields (and maybe others)
	- `type (string ENUM)`: the type of message being sent
	- `requestId (integer)`: disambiguates different listeners happening simultaneously. Exempted in specific “initialization” requests. Decided by the client, and must be unique for each request.

## Initialization

The client starts by setting up a websocket using the secure websocket protocol (`wss://`).

**The client then sends an “init” message of the following format:**

- type: “init”
- version: 1
- authToken: “\<a JWT token\>”
- huntId: “\<the ObjectID of the hunt, as a string\>”

<details>

<summary><b><u>Details</u></b></summary>

- We can add further things to this as we go
- Pydantic model:
```python
from pydantic import BaseModel
from typing import Literal
class InitMessage(BaseModel):
    type: Literal["init"]
    version: int
    authToken: str
    huntId: str
```

</details>

**The server responds with one of:**

- success
	- `type` (`string ENUM`): “initResponse”
	- `success` (`bool`): true
- failure
	- `type` (`string ENUM`): “initResponse”
	- `success` (`bool`): false
	- `errorMessage` (`string ENUM`): “\<error message>”

After a failure response, the server terminates the connection. The below messages can be sent if the server sends a success response.

<details>

<summary><b><u>Details</u></b></summary>

- Possible values of errorMessage:
	- "INVALID_REQUEST": the client sent something malformed
	- "INVALID_TOKEN": the client's auth token is invalid
	- "UPGRADE_API_VERSION": the version that the client requested is too old to be supported
	- "INVALID_API_VERSION": the version that the client requested never existed
- Pydantic models:
```python
from pydantic import BaseModel
from typing import Literal, Union
from enum import Enum

class InitResponseBaseMessage(BaseModel):
    type: Literal["initResponse"]
    success: bool
class InitResponseSuccessMessage(InitResponseBaseMessage):
    pass
class ErrorMessage(str, Enum):
    INVALID_REQUEST = "INVALID_REQUEST"
    INVALID_TOKEN = "INVALID_TOKEN"
    UPGRADE_API_VERSION = "UPGRADE_API_VERSION"
    INVALID_API_VERSION = "INVALID_API_VERSION"
class InitResponseFailureMessage(InitResponseBaseMessage):
    errorMessage: ErrorMessage

InitResponseMessage = Union[InitResponseSuccess, InitResponseFailure]
```

</details>

## Making a request / registering a listener

The client can register a listener by sending the following message 

- type: “addListener”
- requestId: see above
- listenTo: one of the below
	- {type: "upcomingHunts"}: listen for upcoming hunts
	- {type: "huntTeams", includeMembers: \<boolean\>, include: \['members', 'memberProfiles', 'questionsSolvedData']}: listen for teams currently in the hunt
	- {type: "huntTeam", team: "\<object id\>", include: \['members',  'memberProfiles', 'questionsSolved']}: listen for teams currently in the hunt. Also return additional info based on the contents of `include`.
	- {type: "teamJoinRequests", team: "\<object id\>"}: listen to the current set of join requests for a team. Returns the profile of each player on the list of join requests. This API must validate first that the user that originally authenticated under this socket does in fact have access to view the join requests for the team mentioned.
	- {type: "newTeamJoinRequests", team: "\<object id\>"}: listen for any new join requests for a team. This API is different from the teamJoinRequests API because it only returns the profile of the new player that joined.
	- {type: "leaderboard", include: \['score', 'members', 'questionsSolved']}: listen to updates in the list of teams on the leaderboard. Adds additional info based on the contents of `include`.

If the server dislikes the client's request, the server can respond with an error:

- type: “addListenerError”
- requestId: the same integer that the client sent with the initial request
- errorMessage: "<string enum>"

Otherwise, the server responds by immediately sending an "Update" messages and sending further updates when data is updated in the database.

<details>

<summary><b><u>Details</u></b></summary>

- Possible values of errorMessage:
	- "UNAUTHORIZED_ACCESS": the client does not have access to view this resource (return this error if the client tries to view join requests without being the team leader)
	- "INVALID_REQUEST": the request was invalid and did not confirm to the above API spec

- Pydantic models:
```python
from pydantic import BaseModel
from typing import Literal, Union
from enum import Enum

class AddListenerErrorMessage(str, Enum):
    INVALID_REQUEST = "INVALID_REQUEST"
    UNAUTHORIZED_ACCESS = "UNAUTHORIZED_ACCESS"

class AddListenerError(BaseModel):
    type: Literal["addListenerError"]
    requestId: int
    errorMessage: AddListenerErrorMessage
```
</details>

If the server dislikes the client's request, the server can respond with an error:

- type: “addListenerError”
- requestId: the same integer that the client sent with the initial request
- errorMessage: "<string enum>"

Otherwise, the server responds by immediately sending an "Update" messages and sending further updates when data is updated in the database.

<details>

<summary><b><u>Details</u></b></summary>

- Possible values of errorMessage:
	- "UNAUTHORIZED_ACCESS": the client does not have access to view this resource (return this error if the client tries to view join requests without being the team leader)
	- "INVALID_REQUEST": the request was invalid and did not confirm to the above API spec

- Pydantic models:
```python
from pydantic import BaseModel
from typing import Literal, Union
from enum import Enum

class AddListenerErrorMessage(str, Enum):
    INVALID_REQUEST = "INVALID_REQUEST"
    UNAUTHORIZED_ACCESS = "UNAUTHORIZED_ACCESS"

class AddListenerError(BaseModel):
    type: Literal["addListenerError"]
    requestId: int
    errorMessage: AddListenerErrorMessage

InitResponseMessage = Union[InitResponseSuccess, InitResponseFailure]
```

</details>

InitResponseMessage = Union[InitResponseSuccess, InitResponseFailure]
```

</details>


## [optional] Making a request without registering a listener

The client can make a request directly without listening to future updates by using the "getData" method. Otherwise, the syntax is the same. In response to a getData, the server sends exactly one "update/sync" message.

This is optional because we could technically implement the same functionality with regular HTTP requests. I would say that this seems better because we only have to maintain one schema instead of two (+ performance improvements).

- type: “getData”
- requestId: see above
- listenTo: one of the below
	- {type: "upcomingHunts"}: listen for upcoming hunts
	- {type: "huntTeams", includeMembers: \<boolean\>, include: \['members', 'memberProfiles', 'questionsSolvedData']}: listen for teams currently in the hunt
	- {type: "huntTeam", team: "\<object id\>", include: \['members',  'memberProfiles', 'questionsSolved']}: listen for teams currently in the hunt. Also return additional info based on the contents of `include`.
	- {type: "teamJoinRequests", team: "\<object id\>"}: listen to the current set of join requests for a team. Returns the profile of each player on the list of join requests. This API must validate first that the user that originally authenticated under this socket does in fact have access to view the join requests for the team mentioned.
	- {type: "newTeamJoinRequests", team: "\<object id\>"}: listen for any new join requests for a team. This API is different from the teamJoinRequests API because it only returns the profile of the new player that joined.
	- {type: "leaderboard", include: \['score', 'members', 'questionsSolved']}: listen to updates in the list of teams on the leaderboard. Adds additional info based on the contents of `include`.

If the server dislikes the client's request, the server can respond with the same error as above (for the streaming version). No schema changes required.

## Updates

The server can send the full data of an update to a client 

## Disconnecting

- Normally when the client disconnects, the server receives a disconnect event which it can handle.
- The server does not need to retain any data