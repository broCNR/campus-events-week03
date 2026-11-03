# Name: CHEA SOMANARATH

# ID:e20230356

# Gr: I4-GIC-A

## 1. What goes wrong if you use the array index as :key and the list gets filtered while a card has local state?

Using the array index as :key can cause Vue to reuse the wrong component when the list is filtered or reordered. For example, an open details panel might appear on a different event because Vue identifies the component by its position instead of the event's unique ID. Using :key="e.id" helps Vue keep each component associated with the correct event.

## 2. Why is visible a computed and not a function called from the template? What is the difference when you type in the search box?

visible is a computed property because its value depends on the events, search, and category state. Vue caches the computed result and recalculates it only when its reactive dependencies change. A function called from the template runs whenever the component renders, even if the search and category have not changed.

## 3. EventCard emits book instead of changing event.booked. Give two reasons.

First, props are read-only, so EventCard should not directly modify event.booked. Second, emitting a book event keeps the component reusable and separates responsibilities: EventCard reports the user's action, while the parent component (App.vue) decides how to update the booking data.

## 4. You write const { booked } = reactive(event); booked++. The page does not change. Why?

Destructuring booked from a reactive object creates a separate local variable that no longer maintains the reactive connection to the original property. Incrementing booked changes only the local variable, so Vue does not detect a change to event.booked. I should use event.booked++ or access the property through the reactive object.

## 5. Where does myBookings live, and why not in EventCard or EventList?

myBookings lives in App.vue because it owns the events and manages the application's booking state. EventCard only displays an event and emits a booking event, while EventList handles filtering and passes booking events up to its parent. Keeping myBookings in App.vue gives one central place to update bookings and calculate the total number of booked seats.
