Hey everyone 👋

We’ve just released two major **REST API endpoints** for those who want to use FACEIO without relying on browser-side widget instantiation:

### 🧪 `/faceverify`

Programmatically compare two face images to see if they belong to the same person.
Great for backend matching, ID validation, or duplicate detection.

### 🎯 `/agecheck`

Estimate the **age and gender** from a single face image.
Ideal for access gating, age-restricted flows, and demographic insights.

➡️ Both endpoints:

* Work with simple base64-encoded images
* Require **no prior enrollment**
* Are **RAM-based only** (nothing stored or logged)

### 📚 Docs:

* [[Faceverify Endpoint](https://faceio.net/rest-api#faceverify)](https://faceio.net/rest-api#faceverify)
* [[Agecheck Endpoint](https://faceio.net/rest-api#age-check)](https://faceio.net/rest-api#age-check)

Try them out and let us know what you’re building with them. We’re here for feedback, bugs, or suggestions.

Cheers,
**– FACEIO Dev Team**
