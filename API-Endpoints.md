## Info
These are the API endpoints provided by CSGORankMeAPI.

### API Basics
Base endpoint - {yourdomain}/api/v1
Currently we are on v1 of the API.

### Players
* /players - _This endpoint will give you a full list of every player that is stored in your RankMe Database returning their Steam ID, Name, Kills, Deaths, and their ID in the database._

* /players/paginate - _This will return to you a paginated set of 15 players the endpoint will provide you with your current page, the last page in the set, next page URL, previous page URL and total records._

* /players/{id} - _requires the input of the selected players Steam ID and will return all information on that single player in the RankMe database._
