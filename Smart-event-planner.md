Here are a list of "tickets" not so detailed like it would look like in Jira, but for now it is OKish.

You have to decide if a task is implementable or needs other tasks to be done as a precondition! Choose as you like and let us know if you have chosen something. (right now it seems better if you just write it in the chat, asap I will update it here as taken)

Smart Event Planner tasks # TODO

**Concept:**
A platform where users can:
- create events (team/discord/viber meetings, parties, study groups etc.)
- invite others
- suggest times/location
- vote on options

Tech stack:
- REST API (events, users, invitations)
- Database relations (users - events - votes)
- Authentication (later)

Features:
- user registration / login
- create event with multiple date, time options
- invite others (by email)
- participants vote on time/location
- most votes / best options are marked / prioritized

DB-s:
- Users
- Events
- EventOptions (time/place)
- Votes
- Invitations

**TASKS**

**DBs - create the data models for:**\
- [x] ✅ users - Milán\
- [x] ✅ events - Milán \
- [ ] eventOptions - Bogi \
- [ ] votes - Csepi \
- [ ] invitations - Milán \

**Authentication & Users API endpoints:**\
- [ ] user registration - Csepi \ 
- [ ] login - optional\
- [ ] get current user profile - Bogi \
- [ ] modify user profile - Milán \ 
- [ ] delete user - Bogi \
- [ ] suspend/block user - Csepi \

**Event API endpoints:
- [ ] create event - Bogi
- [ ] get all events - Csepi
- [ ] get most voted events - Milán