This project arises from a need to create a low-cost, web-based news channel to distribute information across two campuses. The ideas is to use a central web newsserver that sends pages that expire and are refreshed with the next news item automatically. The idea is to manage content supplied in Power Point, Photograph and PDF formats and deliver it to dedicated web browsers located in various strategic locations around the campus. Although the messages are selected at random, they are assessed a priority value which determines how often the message will be display relative to the other messages.

There are 4 main web controllers to this system

1. **Content manager:** allows privileged users to identify content, type, priority, duration, and location of news items to be displayed.

1. **Scheduler:** combs the database looking for valid content ready for display and develops the hot list for the content being queued

1.  **Viewer:** reads the hot list, calls the appropriate display service to display the next item and closes the display when the item show is over.

1. **Administration:** allows the overall control of the service and generate a dashboard that summaries status and statistics.

Although any browser can be used, this project is well suited for deployment of obsolete computers (like 9 yr old iMacs) as display devices for this project.