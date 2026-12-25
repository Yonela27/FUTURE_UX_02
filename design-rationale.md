# Design rationale

## Overview
Book Your Glow is a mobile app for booking salon appointments in Durban. It lets a client choose a service, pick a time and secure the slot in three steps, without calling or messaging the salon.

## UX flow
Welcome → (Login) → Choose service → Pick time → Confirm → Success.

New users tap **Get Started** and go straight into booking, so they see the value before being asked for anything. Returning users tap **Login**. Each booking screen is labelled "Step 1/2/3 of 3" and has a progress bar, so people always know how far they are. One primary button per screen keeps the next action obvious.

## Usability decisions
- **Easy to undo:** every screen from Login to Confirm has a back arrow in the same top-left position, so users can correct a choice without starting again.
- **Less effort:** the first service, date and time are pre-selected, and each service card shows its price and duration, so people can compare options without opening anything.
- **Clear availability:** booked slots are struck through, not just greyed out, so the state does not rely on colour alone. A note explains that the chosen service takes about 3 hours.
- **No surprises:** the Confirm screen summarises service, stylist, date, duration, location and total before payment. The R100 deposit and the free-cancellation window (24 hours before) are shown before the user pays.
- **Readable and tappable:** large full-width buttons and 44px back buttons, dark text on a cream background for strong contrast, short labels and consistent card styling across screens.
- **Reassurance:** the success screen confirms the deposit, restates the booking details and promises a reminder on the day.

## Real-world booking considerations
- **Slot availability:** slots must reflect real-time availability, and the length of the chosen service has to fit the stylist's day.
- **No-shows:** the deposit and the cancellation window protect the salon's income and give clients flexibility.
- **Accounts:** login and sign-up let people reschedule or cancel, and view past bookings.
- **Payment and reminders:** payment failures need clear error messages, and reminders reduce missed appointments.
- **Next iteration:** error and empty states, a rescheduling flow and a stylist picker.
