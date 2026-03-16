# Fast-paced Multiplayer Network
*reference: Fast-paced Multiplayer by Gabriel Gambetta*
## Pt. 1 Client-Server Game Architecture
Anti-cheating essence: **Don't trust the player**
- Authoritative servers and dumb clients
  - straightforward, but makes games unresponsive to the players
  - All movement/calculation/operations are handled on Server, Clients send request and wait for response passed down from the Server
![alt text](image-2.png)
this process introduces *lag* between your inputs and the response from the server
>> From your point of view, what happened is that you pressed the right arrow but nothing happened for a tenth of a second; then your character finally moved one square to the right. This perceived lag between your inputs and its consequences may not sound like much, but it’s noticeable – and of course, a lag of half a second isn’t just noticeable, it actually makes the game unplayable.

## Pt. 2 Client-Side Prediction and Server Reconciliation
*This part focus on \*Autonomous Proxy*
### Client-Side Prediction
- Idea: If the game world is deterministic enough, we can send the inputs to the server and **immediately process** them **on** the **client**
  - meaning, we *predict* what the game state will be like after the server has processed the inputs.
  - eliminates the delay, or say "lag", between receiving inputs and rendering its effects
  - no visible mismatch on the screen, most likely

If not performing the client-side prediction, it could lead to greater lag
Once we receive the response, then we play the animation montage
![alt text](image-3.png)

Under the assumption that **"the inputs we send will be executed successfully(since the world is deterministic)"**, when the "true" game state was sent up from the server, the local calculated/simualted state will match the "true" state.

#### Synchonization Issues
We're likely to come across a situation,say the movement is done on the client in a relatively short time whereas the delay is a bit long, which a few movements might be done on the client side
EXAMPLE:
- 2 consecutive moves on the client side(100ms per operation)
- 250ms per delay turnaround
![](https://gabrielgambetta.com/img/fpm2-04.png)
- turns out *Jittering*
- cannot process all the commands on time

### Server Reconciliation
To address the issue above, we introduced **Server Reconciliation**
Core Idea: the client sees the game world in **present time**
Three moves:
1. Input Buffer
the client adds a **sequence number** to each request, e.g. Request #1, Request #2, etc.
2. Verification
As an example in the picture below, when 'time = 250ms'(Request #1 was just about done)
The Server sets the position to 'x = 11'(since it's authoritative)
Then, we discard the copy of Request #1 on the *client*
(Since we know there are request on the way processing)
So we apply the client-side prediction once again based on the last authoritative state sent by the server
3. Reprediction
Reprediction all the unprocessed commands in the queue in order(here is Request# 2)

![](https://gabrielgambetta.com/img/fpm2-05.png)


## Pt. 3 Entity Interpolation
*After talking about Autonomous Proxy, this part is the turn for \*Simulated Proxy*
### Server Time Stop
When more than one Client connects to the Server, inputs were sent by many clients simultaneously at a fast pace.
- Simple Idea: Update the game world and broadcast the new game state to clients whenever the Server receives input
  - consume too much CPU & bandwidth

- Better Solution: Time Step
  - **queue** the client inputs as they are received
  - update **periodically** at low frequency, e.g. 10 time/second
  - the game world updates are independent of the presence and amount of client input, at a predictable rate

* Client 1 as seen by Client 2
![](https://gabrielgambetta.com/img/fpm3-01.png)
  - But this could also leads to the problem of not being smooth
  - discrete jumps every 100ms(time step) instead of smooth movement

### Dead Reckoning
Roughly predict the *possible position* before the next true game state being sent by the Server(during the 'lag' time)
Assume the player's heading will remain the same in this interval
Mostly apply to low-speed situations(e.g. battleships)

I. Linear Projectile
$$P_{now} = P_{last} + (V_{last} \times \Delta t)$$

II. High-Order Projectile
$$P_{now} = P_{last} + (V_{last} \times \Delta t) + \frac{1}{2} a (\Delta t)^2$$

#### Correction
depending on a lot of factors
1. Threshold
2. Interpolation
3. Client-Side Prediction

### Entity Interpolation
- Applies to all scenarios where the player's **direction** and **speed** can change instantly, e.g. 3D shooters
  - Meaning positions and speeds can no longer be predicted from previous data
  - We do **no prediction** at all! Thus the other entities will be shown delayed slightly in time
- What is known to us is the **authoritative position data** sent every time step(say 100ms)

![Interpolation](https://gabrielgambetta.com/img/fpm3-02.png) 

>> ps. Note that using this technique, every player sees a slightly different rendering of the game world, because each player sees itself in the present but sees the other entities in the past.

## Pt. 4 Lag Compensation
Problem: 
- Since we know *Entity Interpolation* brings in a slightly delay between **actual position**(inputs of Autonomous Proxy, local) and **visual position**(As a Simulated Proxy on the other client's end) in a client's view
- Thus in fast-paced multiplayers, take *3D shooter* as example, headshot might be impossible because of this lag/delay, since we are literally aiming others 100ms ago(their visual position, instead of their actual position)

A relative simple solution:
- When you shoot, client sends this event to the server with full information: the exact time-stamp of your shot, and exact aim of the weapon
- **CRUCIAL**: Since the server gets with full information, it can authoritatively **reconstruct** the world at any instant in the pass. In particular, it can reconstruct the world exactly as it looked like to any client at any point in time
- This means the server can know exactly what was on your weapon's sights the instant you shot. It was the *past* position of your enemy's head, but the server knows it was the position of their head in your present
  - We RECONSTRUCT the world in the past and view it as the basis of the judgement by the Server

About Reconstruction:
We shouldn't use any result of interpolation to do lag compensation(rewind), instead we **should** use the Server's **authoritative** snapshot 

### Delve a Little Deeper Into Server Side
- The Server maintains a **Circular History Buffer**
  - The Server saves the **physical state** of all players **every frame**.(Snapshot)
    - Position
    - Rotation
    - Current Animation frame/pose
    - Hitbox Offset
  - Data Structure: Usually Map/Array using TickID/Time as index
    - e.g.  
    ```cpp  
    History[Tick_500] = {PlayerA: {pos,rot}, PlayerB:{pos,rot}...};
    ```
- Now the Fire Message is received by the Server
  - Let's say Fire Message told the Server "I fired at t = 1000" (Assume the current time of the server is t = 1100)
  - Rewind/Reconstruct: 
    - the Server go to the **History Buffer** and find out the snapshot at t = 1000
    - the Server, temporarily, move everything back the the state at t = 1000
    - Perform the line trace
    - After the line trace, put everything back to state in t = 1100(Hitbox, etc.)
- When to discard history info?
  - Depending on **Buffer Length**
  - or it might be circularly overrided




