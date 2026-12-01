---
tags:
 - Hard
---

https://leetcode.com/problems/meeting-rooms-iii

## Problem Understanding

You have `n` meeting rooms (numbered `0` to `n - 1`) and a list of meetings, each `[start, end]`. Assign each meeting to a room in order of start time:

1. Process meetings in **chronological order** (by start time).
2. When a room is **available**, use the **smallest room number**.
3. When **no room is available**, wait until the earliest-ending meeting finishes, then use that room and extend its usage so the new meeting ends at `(previous_end + (end - start))` (the new meeting’s duration is preserved).
4. Return the **room number** that held the **most** meetings; if tied, return the **smallest** room number.

## Solution Approach

1. **Sort meetings** by start time so we process in chronological order.
2. **Two heaps**:
   - **`available_rooms`**: min-heap of room IDs (so we always pop the smallest available room).
   - **`used_rooms`**: min-heap of `(end_time, room_id)` (so we quickly find the room that frees up earliest).
3. **For each meeting** `(start, end)`:
   - **Free rooms**: While the earliest end time in `used_rooms` is `<= start`, pop those entries and push the room IDs back into `available_rooms`.
   - **Assign**:
     - If `available_rooms` is non-empty: pop the smallest room, schedule the meeting to end at `end`, push `(end, room)` into `used_rooms`, and increment that room’s count.
     - If none available: pop the earliest `(next_end, next_room)` from `used_rooms`, schedule the new meeting to end at `next_end + (end - start)`, push `(next_end + end - start, next_room)` back, and increment that room’s count.
4. **Answer**: Return the room with the **maximum** count; use **smallest room number** as tiebreaker. This is done with `min(room_freq, key=lambda k: (-room_freq[k], k))` (min over `(-count, room_id)` gives max count, then min room).

## Why This Solution Works

- Processing by start time ensures we never assign a meeting before its start and we respect the “wait for the next free room” rule when no room is free.
- The available heap guarantees we always pick the smallest-numbered free room.
- The used heap lets us free all rooms that have ended by the current meeting’s start in one loop, then either use a free room or extend the meeting that ends soonest. Extending by `(end - start)` keeps the new meeting’s duration correct when it has to wait.
- Counting per room and then taking the max (with tiebreaker) gives the required answer.

## Layman Explanation

Meetings are handled in time order. You keep a list of free rooms (prefer the smallest number) and a list of rooms in use with their end times. When a new meeting starts, first return any rooms that have already finished to the free list. If there’s a free room, use the smallest one. If not, wait for the first meeting to finish, use that room, and pretend the new meeting ends after its duration from that finish time. At the end, the room that was used the most times (smallest number if tied) is the answer.

## Solution

```python
class Solution:
    def mostBooked(self, n: int, meetings: List[List[int]]) -> int:
        meetings = sorted(meetings)
        room_freq = defaultdict(int)
        available_rooms = list(range(n))
        heapq.heapify(available_rooms)
        
        used_rooms = []
        
        for start, end in meetings:
            while used_rooms and start >= used_rooms[0][0]:
                free_room = heapq.heappop(used_rooms)
                heapq.heappush(available_rooms, free_room[1])
            if available_rooms:
                room_to_use = heapq.heappop(available_rooms)
                heapq.heappush(used_rooms, (end, room_to_use))
                room_freq[room_to_use] += 1
            else:
                next_end, next_room = heapq.heappop(used_rooms)
                heapq.heappush(used_rooms, (next_end + end - start, next_room))
                room_freq[next_room] += 1

        return min(room_freq, key=lambda k: (-room_freq[k], k))

# Time: O(M log M + M log N) — sort meetings O(M log M); per meeting, free rooms (amortized O(log N) each) and heap ops O(log N); M meetings.
# Space: O(N + M) — heaps O(N), room_freq O(N), sorted list O(M).
```
