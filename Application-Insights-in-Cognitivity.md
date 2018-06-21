Application Insights is an extensible Application Performance Management (APM) Azure service for web developers on multiple platforms. Use it to monitor your live web application.

The Application Insights feature of Cognitivity is used in the frontend and can also be used in the backend.

* In the Backend - track user requests.
* In the Frontend - track user events while answering a test.

***

The user events are tracked by the ApplicationInsightsTracker class in app/model/ApplicationInsights.

This class exposes an API for defining and tracking different events, which are to be called while a user/subject answers a test.

The current supported events are:
* trackNumberOfAnswersSwitches - count how many times a subject has changed they're answer in a question.
* trackQuestionElapsedTime - measure how long it took for the subject to answer a question.

***

### Expanding the API:
Every developer can choose to expand the API of tracked events, and track new data.

To do so, follow these steps:
* Create a class method in the ApplicationInsightsTracker, which takes as parameters the metrics you want to track.
* This method will call AppInsights.trackEvent(eventName, eventProperties, eventMeasurements) in order to communicate this event with the Azure service.
* In the test component you want to track this event (test, block, question...), retrieve the singleton instance of this class by calling ApplicationInsightsTracker.getInstance.
* Call the new method you defined on this instance when the event occurs, with the collected data.