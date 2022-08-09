- Go to the following URL with the Google account you want to setup [https://www.google.com/script/start/](https://www.google.com/script/start/) and click on "Start Scripting":

<img width="1512" alt="image" src="https://user-images.githubusercontent.com/2553459/183534143-5b6232a8-2a1a-41b8-9327-1e38d93588d8.png">

- Now click on "New Project":

<img width="1512" alt="image" src="https://user-images.githubusercontent.com/2553459/183534434-c52f03a2-58ba-4980-ab8f-fec67958fde0.png">

- Copy the [`events.gs`](https://github.com/oscarmcm/neocal/blob/main/events.gs) code.
- Paste the code in the editor and be sure to update the `Calendar Ids` list with the IDs get got from the [previous step](https://github.com/oscarmcm/neocal/wiki/Obtain-your-Google-Calendar’s-ID:).

<img width="1512" alt="image" src="https://user-images.githubusercontent.com/2553459/183535043-740ed4e0-dd49-4dae-8c94-b8efe5f3631c.png">

- On the left side click on "Services", then select the "Calendar API", and finally save it:

<img width="1512" alt="image" src="https://user-images.githubusercontent.com/2553459/183535501-0739449f-fa8c-4cd4-8dc4-5cb6c60bdeb6.png">

- Click on "Implement" and select the "New Implementation" option:

<img width="1512" alt="image" src="https://user-images.githubusercontent.com/2553459/183535686-f327adc2-aafd-4f87-a532-f965889c11d5.png">

- On the configuration modal, click on the "select type" config and select "Web Application", now in the "Who has access" select "Everyone"
    - This will allow to retrieve our calendar information without the needed of having an authenticated request, or a Google account.

<img width="1512" alt="image" src="https://user-images.githubusercontent.com/2553459/183536284-6121dbab-dd95-4765-b112-f4b055b96132.png">

- Click on save, wait until the setup completes, and then grant the access to your data to the app.
- Once its done and you've already granted the permissions to the app, copy the URL returned and click on "Done":

<img width="1512" alt="image" src="https://user-images.githubusercontent.com/2553459/183537035-07820d2e-26e3-44c7-9b77-3883df1cd58c.png">

- Paste the URL in the `endpoint` key for your `neocal` config ([config.ini](https://github.com/oscarmcm/neocal/wiki/NeoCal-Config-File)).

That's it.
