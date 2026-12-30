| What you measured                      | Before the fix       | After the fix      |
| -------------------------------------- | -------------------- | ------------------ |
| `loopMaxMs` with 20,000 sessions        | 43.8 ms              | ~12 ms (estimated) |
| `loopMaxMs` with 100,000 sessions       | 210.4 ms             | 22.8 ms            |
| Slowest `/health` during 50,000 events  | ~1.4 s (estimated)   | ~10 ms (estimated) |
| Slowest `/health` during 200,000 events | ~16.5 s (estimated)  | ~15 ms (estimated) |
| Signup time with 26 letters + `!`      | 0.970991 s           | ~1 ms (estimated)  |
| Signup time with 30 letters + `!`      | ~13 s (estimated)    | ~1 ms (estimated)  |


1. What causes each complaint, and how did you fix it?\
   complaint1 -> server was freezing for couple of seconds fix -> when a customer signin it creates a session and keep it inside map now interval call every 2 sec loops over all the sessions\
   and check for time it was created minus with now and removes the session beyond 10min along with it was performing a json.stringify on every loop which was unnesrray to i removed it and server stuck \
   problem solved\

   cmplaint2 -> when a partner send events to your server through webhook it freeze the server for seconds -> fix -> first in this case we are simulating webhoook behaviour as we recive no of events
   thorugh webhook backed traverse over it create event with id and items contains 1tp 5 and then keep all events inside queue now the problem was it call drain after queueing in drain we were doing some

   calculation over items of event but we were pass the event through queue shift which untill queue gets empty shift is heavy operation it takes n2 so use queue pop or head traversal along with bathcing help

   reducle loopmax time

   complaint3 -> one signup freeze the server for 15 sec fix was fixing the worng regex expression using zod email validation and adding addition charcter limit addictionaly rate timing can also help

3. The developer said the webhook can't block because it uses async and await. Why is that wrong?\
using async dont assign it diff thread to process. it just queue taks in microque since hadlerequest retuen instanlt it just fill the microqueeu and starve the eventloop
   
