Every day, I want to upload a photo of each of my loved ones from Google Photos to a Facebook album I have for each of them.



So this chatbot needs to know the following information

1. Credentials to chat with user
  * On Facebook Messenger via [Messenger Platform](https://developers.facebook.com/docs/messenger-platform)
  * On LINE via [Messaging API](https://developers.line.me/en/services/messaging-api/)
1. Credentials to get photos (from Google Photos via [Picasa Web Albums Data API](https://developers.google.com/picasa-web/))
1. Credentials to upload photos (to Facebook via [Graph API](https://developers.facebook.com/docs/graph-api/))
1. Credentials to record progress on spreadsheet (to Google Sheets via the [Sheets API](https://developers.google.com/sheets/api/))
1. Who the loved ones are
  * Name
  * Birth datetime

And the chatbot's job is as follows for each (specified) loved one

1. Wait for user to message something like "let's upload" (pick random loved one) or "let's upload photos of <name>" (pick specified loved one)
1. Check if an album has been created for each year from birth till now. If not, create one.
1. Find the latest day which has no photos on Facebook Album but does have at least one photo on Google Drive
1. Show the photos from that day to the user and ask which one to upload. Options
  * Upload [0-9]* (upload this photo to Facebook and mark the day as done. Go to next step.)
  * Ignore [0-9]* (hide this photo and don't show it again for this loved one. Stay on this step)
  * Skip (do nothing and show photo for the next day)
  * Quit (do nothing and end)
1. Ask if they want to upload another photo. Options:
  * Yes, same loved one
  * Yes, different loved one
  * No, I'm good

\* A "day" starts and ends at the time they were born.

## Questions
* Should I use hubot or Google Assistant?