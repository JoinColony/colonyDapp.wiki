This document explains the strategy behind the responsive design decisions we made regarding the dApp.

### tl;dr:

- user profile: "minimal", fully responsive design
- board view: deliver a completely different experience to mobile users (maybe just a list of tasks, activity, etc.)

### Strategy

Different parts of our dApp will potentially be used by different user groups. For the "user profile" / "dashboard" part we imagine that it'll also have a function of a marketing page which should work on mobile phones (and is going to be used on these). People registering for the token sale and doing the KYC process want to have a user experience on the phone which is as pleasant as on the desktop (at best). So for this part we're aiming to prepare a fully responsive design (maybe even "mobile first"). It will be a "minimal" responsive set as we're not doing specific tablet size designs. The tablet landscape design will look exactly like the desktop version, but a bit squeezed in. The portrait design will look exactly like the mobile version but a bit stretched out.

The board view part of the dApp however is not to be done fully responsive. We'll deliver a special version of the page to mobile users and the desktop page to tablets (basically how github does it). This might be tough without device detection on the server. So this has to be done on the client side before loading the actual dApp.