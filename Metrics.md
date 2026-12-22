
# E. Metrics

## 1. Metrics Description – HEART Framework

Athlete Hub uses the HEART framework to evaluate the user experience and application performance. HEART includes five dimensions: Happiness, Engagement, Adoption, Retention, and Task Success.

### 1.1 Happiness

Happiness measures users' satisfaction with the application.

Potential indicators include:
- User feedback and ratings.
- Overall satisfaction with the application.
- Feedback about the usability of athlete profiles and networking features.

### 1.2 Engagement

Engagement measures how actively users interact with Athlete Hub.

Relevant indicators include:
- Profile views.
- Statistics views.
- Contact button clicks.
- Interactions with other athletes.

### 1.3 Adoption

Adoption measures how effectively the application attracts new users.

Potential indicators include:
- New account registrations.
- Successful account creation.
- First-time user logins.

### 1.4 Retention

Retention measures whether users continue using the application over time.

Potential indicators include:
- Returning users.
- Repeat logins.
- Continued use of networking and profile features.

### 1.5 Task Success

Task Success measures whether users can successfully complete important tasks.

Relevant tasks include:
- Creating an account.
- Logging into the application.
- Creating an athlete profile.
- Viewing athlete information.
- Discovering other athletes and interacting with them.

## 2. Metrics Collection

Athlete Hub uses Firebase Analytics to collect application usage events and monitor user interactions.

The project includes the following analytics events:

| Event | Purpose |
|---|---|
| profile_view | Tracks athlete profile views |
| statistics_view | Tracks views of athlete statistics |
| contact_button_click | Tracks clicks on the Contact button |
| contact_action | Tracks contact-related interactions |

These events help evaluate engagement with athlete profiles and networking features.

## 3. A/B Testing

Firebase Remote Config and A/B testing are used to evaluate alternative application designs and feature configurations.

The project includes experiments involving:

- Athlete Statistics Display: Comparing card-based and list-based layouts.
- Contact Button Display: Evaluating the impact of displaying a Contact button on user interactions.

The results can help the team understand how interface changes affect user engagement and feature usage.
## 4. Metrics Collection Reference

For additional details about the metrics collected by Athlete Hub, see the [METRICS.md](https://github.com/JavRamirezz/AthleteHub/blob/main/docs/METRICS.md) file.
