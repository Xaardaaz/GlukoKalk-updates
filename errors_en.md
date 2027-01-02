# GlukoKalk error codes

[Wersja polska](errors_pl.md) · [Main page](README.md#english)

The app shows these codes since version 1.0.13. When you report a problem, just quote the whole code, such as **Error47.7**.

```
Error47.7: Couldn't delete the request. The server denied access.
```

- **47** shows where in the app the error happened.
- **7** is the reason given by the server. Not every error has one.

Hints about incorrectly filled fields have no code, because they are not app errors.

## Reasons

| Ending | Meaning |
|---|---|
| none | The server gave no reason, or the error happened on the phone |
| .2 | Unknown server error |
| .5 | Data not found |
| .7 | No permission |
| .8 | Server limit reached, try again later |
| .9 | The operation isn't possible in the current state of the data |
| .14 | No connection to the server |
| .16 | Your session has expired, sign in again |
| .403 | GitHub is limiting requests, try again later |
| .404 | File not found on GitHub |

Error27, Error28 and Error111-Error115 were added in version 1.0.14, and Error116-Error119 in 1.0.15. Error32 appears only in versions up to 1.0.14.

## Account and name

| Code | Message |
|---|---|
| Error11 | Couldn't save the name. |
| Error12 | Couldn't finish deleting the account. Check your connection and try again with the same Google account. |
| Error13 | Can't start sign-in without an activity context. |
| Error14 | Google Sign-In is not configured (default_web_client_id). |
| Error15 | Unexpected sign-in credential type. |
| Error16 | Google sign-in failed. |

## Data on your phone

| Code | Message |
|---|---|
| Error21 | Couldn't read the data saved on this phone. |
| Error22 | Couldn't change your favourites. |
| Error23 | Couldn't save the unit. |
| Error24 | Couldn't save settings. |
| Error25 | Couldn't save the meal. |
| Error26 | Couldn't delete the meal. |
| Error27 | Couldn't save the dish. |
| Error28 | Couldn't delete the dish. |

## Products and EAN codes

| Code | Message |
|---|---|
| Error30 | Couldn't reach Open Food Facts. You can add the product manually. |
| Error31 | Couldn't sync the shared database. |
| Error32 | Couldn't load new products. |
| Error33 | Couldn't load the EAN review queue. |
| Error34 | Couldn't save the product. |
| Error35 | Couldn't send the product for EAN review. |
| Error36 | Couldn't add the product to the shared database. |
| Error37 | Couldn't reject the product. |
| Error38 | Couldn't delete the product. *(custom product)* |
| Error39 | Couldn't delete the product. *(shared database)* |
| Error40 | Couldn't change product visibility. |
| Error41 | Couldn't approve the variant. |
| Error42 | Couldn't reject the report. |

## Curators, requests and product reports

| Code | Message |
|---|---|
| Error43 | Couldn't load curators. |
| Error44 | Couldn't load reported products. |
| Error45 | Couldn't load requests. |
| Error46 | Couldn't review the request. Check your permissions and connection. |
| Error47 | Couldn't delete the request. |
| Error48 | Couldn't send the request. |
| Error49 | Couldn't update the curator. |
| Error50 | Couldn't remove curator status. |
| Error51 | Couldn't change the curator licence. |
| Error52 | Couldn't extend the status. |
| Error53 | Couldn't submit. Please try again. *(curator application)* |
| Error54 | Couldn't submit. Please try again. *(product report)* |
| Error55 | Couldn't load reports. |
| Error56 | Couldn't update the report. |
| Error57 | Couldn't delete the report. |

## Tickets and appeals

| Code | Message |
|---|---|
| Error61 | Couldn't load tickets. *(my tickets)* |
| Error62 | Couldn't load tickets. *(admin panel)* |
| Error63 | Couldn't load appeals. *(my appeals)* |
| Error64 | Couldn't load appeals. *(admin panel)* |
| Error65 | Couldn't create the ticket. |
| Error66 | Couldn't send the message. |
| Error67 | Couldn't close the ticket. |
| Error68 | Couldn't send the appeal. |
| Error69 | Couldn't save the decision. |
| Error70 | Couldn't save the conversation. |

## Announcements and polls

| Code | Message |
|---|---|
| Error71 | Couldn't load announcements. |
| Error72 | Couldn't send the announcement. |
| Error73 | Couldn't save changes. |
| Error74 | Couldn't submit your vote. The poll may have ended. |
| Error75 | Couldn't change announcement visibility. |
| Error76 | Couldn't delete the announcement. |

## Admin panel

| Code | Message |
|---|---|
| Error81 | Couldn't save the contact details. |
| Error82 | Couldn't change the setting. |
| Error83 | Couldn't load administrators. |
| Error84 | Couldn't grant permissions. |
| Error85 | Couldn't load users. |
| Error86 | Couldn't finish the change. Check your permissions and connection. |
| Error87 | Only the primary administrator can change this permission. *(duplicate EANs)* |
| Error88 | Only the primary administrator can change this permission. *(history entries)* |
| Error89 | Only the primary administrator can remove administrators. |

## Health log, reports and backup

| Code | Message |
|---|---|
| Error91 | Couldn't read the health log. Your data stays on this device. |
| Error92 | Couldn't save changes to the health log. |
| Error93 | Couldn't save the CSV file. |
| Error94 | Couldn't save the PDF report. |
| Error95 | Couldn't prepare the report. |
| Error96 | Couldn't save the backup. |
| Error97 | Couldn't read the backup. |

## Updates

| Code | Message |
|---|---|
| Error101 | Couldn't load the changelog. Check your internet connection. |
| Error102 | Couldn't check for updates. Check your internet connection. |
| Error103 | Couldn't download the update. Check your connection and free storage. |

## Wiki and admin panel rules

| Code | Message |
|---|---|
| Error111 | Couldn't load the Wiki pages. |
| Error112 | Couldn't save the page. |
| Error113 | Couldn't delete the page. |
| Error114 | Couldn't save the deletion times. |
| Error115 | Couldn't load the list of error codes. |
| Error116 | Couldn't save the curator program rules. |
| Error117 | Couldn't unlock requests. |
| Error118 | Couldn't check what can be deleted. |
| Error119 | Couldn't delete some cases. |