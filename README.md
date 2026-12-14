# WhatsApp water reminder

A Windows desktop utility written in C++ with MFC. A timer sends a reminder through CallMeBot while the application is open.

## Build and run

```sh
git clone https://github.com/junesjw/water-reminder-app.git
cd water-reminder-app
```

Open `WaterReminderApp.sln` in Visual Studio with the C++ desktop tools and MFC installed. Build the solution and launch the app.

Use your own CallMeBot WhatsApp credentials. Enter the phone number and API key in the dialog or set both `PHONE_NUMBER` and `API_KEY` in the environment before launching the program. Keep both values out of the repository, screenshots and shared logs.

Set the interval in **milliseconds**. For example, `3600000` means one hour. Enter a message or leave the field blank for “Drink some water!” Select **Start** to enable the timer and **Stop** to cancel it.

## Limits

The app sends the phone number, message and API key to a third party in the request URL. Requests run from the dialog's timer callback. A slow response can temporarily block the interface.

The [dialog implementation](WaterReminderAppDlg.cpp) contains the timer, message handling and request code.

[MIT license](LICENSE)
