# Specs — index

The specs of what this repository does: the spec answers *why*, the code answers *what*. Paths and method are those of
GuestFlow ([specs/README.md](https://github.com/adn-dev-adrien/guestFlow/blob/master/specs/README.md)); a spec cited but absent here is one of GuestFlow.
Paths `server/src/plugins/…` and `client/src/plugins/…` are where GuestFlow lays this repository.

## platforms

- `airbnb-mail-intake` — Airbnb intake plugin fills the iCal placeholder fiche from the booking e-mail and reconciles the payout. Code: `server/src/plugins/airbnb-intake/intakeService.js`, `server/src/plugins/airbnb-intake/mailParser.js`.
- `airbnb-contact-userscript` — (Implemented) userscript on Airbnb's host reservation page completes the guest's phone, e-mail language and city; carrier shared with Booking through the SDK. Code: `server/src/plugins/airbnb-intake/pageParser.js`, `server/src/plugins/airbnb-intake/contactService.js`, `server/src/plugins/sdk/pageIntake.js`.
- `airbnb-scheduled-messages` — (Implemented) Airbnb's own scheduled quick replies carry GuestFlow's texts and a `/a/<confirmation code>` link to the stay app; the guest app owns the link and its pages, airbnb-intake resolves the code through an SDK provider. Code: `server/src/plugins/airbnb-intake/scheduledMessages.js`, `server/src/plugins/airbnb-intake/stayCodeResolver.js`, `server/src/plugins/guest-app/controllers/stayCodeController.js` (route `/a/:code`), `server/src/domains/emails/utils/platformMessageRender.js`, `client/src/plugins/airbnb-intake/ScheduledMessagesSection.jsx`.
