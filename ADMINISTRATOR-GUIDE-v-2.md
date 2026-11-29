# GLAAMS Administrator Guide — Version 2

**For:** Platform administrators who manage specialists, services, bookings and availability  
**Admin platform:** Strapi 5.60.0 and the GLAAMS Market Admin page

This guide uses the labels you will see in the admin screens. Strapi may show small wording differences depending on the language selected for the admin panel.

## Start here

Use the **Strapi admin panel** to add or edit profiles, services, service configurations, specialist accounts and service packages. Use **Market Admin → Schedule** to change a specialist’s working hours for a particular week or block time in their calendar.

The usual setup order is:

1. Create the service, if it does not already exist.
2. Create the specialist profile.
3. Create one service configuration for each service the specialist offers.
4. Link the specialist to the services shown on their profile.
5. Create the specialist’s login account and link it to the profile.
6. Set the specialist’s working hours and add any time off or outside commitments.
7. Create a service package only if you want to offer a named bundle of services.

In Strapi 5, open **Content Manager**, choose the item type from the left menu, and select **Create new entry**. For content with language versions, choose the correct language in the language selector. **Save** keeps a draft. **Publish** makes a published profile, service or configuration visible to the platform. Some schedule and package records do not have a Publish button; saving them applies them immediately.

## 1. Create a service

A **Service** is the main type of treatment shown on the website. It can have its own information page and can contain sub-services. It is a general service listing; the price, duration and booking availability for an individual specialist are set in that specialist’s configuration.

1. In Strapi, open **Content Manager → Service → Create new entry**.
2. Select the language, if the language selector is shown.
3. Enter **Name**. Strapi can fill in **Slug** from the name; check that it is readable and unique.
4. Add the customer-facing information that applies: **Page title**, **Short description**, **Description**, **How It Works**, **Benefits**, **FAQ**, and images or icon, where available.
5. Set **Is Active** to on if customers should be able to see or choose this service.
6. Add **Sub Services** if this service has more specific options. Create the sub-service first if it is not in the list.
7. Save, then select **Publish**.

Do not use the **Specialists** or **Specialist Configs** fields as a substitute for creating a service configuration. The configuration is what sets an individual specialist’s offer, price and duration. Specialist-to-service links are also used to show the right service filters and profile information, so update those links when you set up a specialist.

## 2. Create a specialist profile

The profile is the public-facing page for one professional. Create the service records first so they are available to select.

1. Open **Content Manager → Specialist → Create new entry**.
2. Choose the language version, if shown.
3. Enter **First Name** and **Email**. Add **Last Name**, **Phone**, **Location**, **Profession**, **Experience**, **Impression**, and **Bio** as supplied by the specialist.
4. Add a **Main Photo** and any **Gallery Photos**. Use clear, approved images.
5. Select the relevant **Languages**, **Locations**, and **Services**. These help customers find and filter specialists.
6. Select the correct **Market**. A specialist must belong to the market where they will take bookings.
7. Set **Is Active** to on only when the profile is ready to be offered to customers.
8. Leave **Service Configs**, **Availability Rules**, **Availability Windows**, **Availability Exceptions**, **Busy Blocks**, and **Service Packages** alone here. They are managed as separate records or from the schedule page.
9. Save, then select **Publish**.

The **Cal Username** field is retained for older records. The current GLAAMS booking flow does not use the old Cal.com event ID as the connection for a booking. Do not delay a new profile because you do not have a Cal.com username or event type ID.

## 3. Create a service configuration for the specialist

A **Service Specialist Config** (also shown as **Service Specialist Configuration**) connects one specialist to one service. Create one configuration for every service that specialist is allowed to offer. This is where you set that person’s booking title, price, duration and preparation time.

1. Open **Content Manager → Service Specialist Config → Create new entry**.
2. Select the **Specialist** and the matching **Service**.
3. Select the correct **Market**, if the field is shown.
4. Enter **Title**. This is the name customers see for this specialist’s offer.
5. Enter **Price** and **Duration** in minutes. Both are required. Confirm the agreed price and appointment length with the specialist or market manager.
6. Set **Is Active** on if customers can book this offer. Use **Display Order** to choose its position in lists, if needed.
7. Add a **Description** or **Image** if needed. If no configuration image is provided, the service’s image can be used.
8. Set **Preparation Buffer Minutes** and **Cleanup Buffer Minutes** if the specialist needs time before or after the appointment. These minutes block extra calendar time around the service.
9. Save, then select **Publish**.

Do not fill in **Cal Event Type Id** for a new setup. It is a legacy field and is not used by the current booking flow. The specialist and service links are the important connections. When selecting compatible services, choose only configurations that can actually be performed together; compatibility affects whether customers can book services in one appointment.

## 4. Create a login for the specialist

This is the account the specialist uses to sign in to the GLAAMS specialist area. It is different from an administrator account for the Strapi control panel.

1. In Strapi, open **Users & Permissions → Users** and choose **Add new user** (the wording can vary slightly).
2. Enter a unique **Username** and the specialist’s **Email**.
3. Set a temporary password following your organisation’s password policy. Share it through an approved private channel; do not put it in this guide or in a public note.
4. Set **Confirmed** to on, **Blocked** to off, and **Role** to **Authenticated**.
5. In **Specialist**, select the profile you created. This link must point to the correct person.
6. Save the user.

Do not choose an administrator role for a specialist. If you are creating a market administrator instead, that is a separate account setup: the account needs the correct **Market Admin** setting and **Admin Market** assignment. Ask the person responsible for platform access to set those fields.

## 5. Set working hours in Market Admin

The booking calendar uses dated working-hour records called **Availability Windows**. The easiest way to manage them is the calendar editor, which creates or updates the records for the selected week.

1. Sign in to the GLAAMS website as a market administrator and open **Admin → Schedule** (the page path is `/admin/schedule`).
2. Choose the specialist from the specialist list. The all-specialists view is useful for bookings, but select one specialist before editing their hours.
3. Choose the date or week, then select **Hours** or **Change hours** in the schedule panel.
4. For each day, switch working hours on or off. For an open day, enter the start and end times. Add separate time ranges if the specialist has a break in the middle of the day.
5. Check that each end time is later than its start time and that the hours match the specialist’s local time.
6. Select **Publish** for the displayed week. Review the result message and the hours shown on the calendar.

This editor publishes hours for the selected week. Repeat the steps for each future week that should be available. It does not mean that every future week is automatically open. Existing bookings are protected: the page can refuse a change that would remove the working hours needed for a booking.

### Availability Windows — what they do

An **Availability Window** is one dated period when a specialist can take an appointment, for example a Tuesday from 09:00–12:00. These dated periods are the actual working hours the booking calendar checks. A window belongs to one specialist and one market. It has a start and end time, a local date, and a source indicating whether it was generated from a rule or entered manually.

Use the **Hours** editor to manage windows. Avoid creating or changing them directly in Content Manager unless you have been asked to correct a specific record; a window must have the correct specialist, date, start and end time. The end must be later than the start and within the same local day.

## 6. Add a one-day change or time off

An **Availability Exception** changes the usual working hours for one date. Use it for a full day off or a one-off schedule change.

1. In Strapi, open **Content Manager → Availability Exception → Create new entry**.
2. Select the **Specialist** and the same **Market** as the specialist.
3. Set **Date** to the affected local calendar date.
4. Choose **Kind**:
   - **Day Off**: the specialist is not available for the whole date. Leave **Intervals** empty.
   - **Hours Override**: use this date’s hours instead of the usual hours. Add the new time ranges in **Intervals**.
5. For an hours override, enter each interval using 24-hour local time. For example:

   ```json
   [{"start":"09:00","end":"12:00"},{"start":"13:00","end":"17:00"}]
   ```

6. Add a short **Note** for administrators, if useful, then save.
7. Check the specialist’s schedule for that date. A day-off exception closes the date; an hours override replaces its usual hours.

If the admin form does not accept the intervals in this format, or the save is refused because of a booking, stop and ask the platform support contact to help. Do not delete a booking to make the schedule change fit.

## 7. Add an outside commitment (Busy Block)

A **Busy Block** marks time when a specialist is occupied outside GLAAMS, such as another appointment, travel or a personal commitment. It reduces the times customers can book but does not change the specialist’s regular hours.

1. Open **Admin → Schedule** and select the specialist.
2. Choose the date and select **Block time**.
3. Enter the start and end time and a short reason, if appropriate.
4. Save and check that the blocked period appears on the calendar.

Busy blocks can also be reviewed under **Content Manager → Busy Block**. Use the schedule page to add or remove them whenever possible. Make sure the block is attached to the right specialist, begins before it ends, and does not duplicate a commitment already entered.

## 8. Availability Rules — the weekly pattern

An **Availability Rule** describes a specialist’s usual weekly pattern and booking limits: the local time zone, recurring weekday intervals, how often appointment start times are offered, how far in advance a booking is needed, and how many days ahead customers may book.

The rule is related to a specialist and market. Its **Weekly Intervals** use weekday numbers from 1 to 7 (Monday is 1 and Sunday is 7). For example, Monday 09:00–17:00 and Wednesday 10:00–14:00 are:

```json
[
  {"weekday":1,"start":"09:00","end":"17:00"},
  {"weekday":3,"start":"10:00","end":"14:00"}
]
```

Other fields:

- **Timezone**: the specialist’s local time zone, such as `Europe/Sofia` or `Europe/Madrid`.
- **Slot Interval Minutes**: how far apart the available appointment start times are, for example 15 or 30 minutes.
- **Minimum Notice Minutes**: the minimum time between now and the start of a new booking.
- **Booking Horizon Days**: how many days into the future customers may book.
- **Is Active**: whether this rule should be used for the specialist.

To view or correct one, use **Content Manager → Availability Rule**. Select the specialist and market, enter the intervals and limits, and save. Use 24-hour local times; an interval must start and end on the same day, and the end must be later than the start.

**Important:** saving a rule does not by itself open dates on the calendar. The current booking calendar checks the dated **Availability Windows**. Use **Admin → Schedule → Hours** to publish the actual hours for each week. If your team has a separate process for generating weeks from a rule, follow that process; do not assume a newly saved rule has opened future dates.

## 9. Create a service package

A **Service Package** is a named bundle of several service configurations for the same specialist, such as a set of treatments sold together. It is optional. Individual services can still be booked without a package.

1. Make sure the specialist’s service configurations already exist and are active.
2. In Strapi, open **Content Manager → Service Package → Create new entry**.
3. Enter the package **Title**, select the **Specialist**, and select the matching **Market**.
4. Set **Package Price Minor Units** to the total price in the smallest currency unit. For example, €120.00 is entered as `12000` (100 minor units equal €1.00). Confirm the currency and amount before saving.
5. Set **Is Active** on when customers should be able to choose the package.
6. Save the package.
7. Open **Content Manager → Service Package Item → Create new entry** for each service in the bundle.
8. For each item, select the package and the matching **Config** (the specialist’s service configuration). Set **Sort Order** to `0` for the first item, `1` for the second, and so on.
9. Save each item, then return to the package and confirm that all items are linked and in the intended order.

The package’s **Specialist** should be the same person selected in every item’s **Config**. A package groups the chosen services and sets their bundle price; it does not create or change the specialist’s service configurations.

## 10. How the records fit together

| Record | Plain-language purpose | Connected to | Where to manage it |
|---|---|---|---|
| **Specialist** | The professional’s public profile | Market, services, configurations, user and schedule records | Content Manager → Specialist |
| **Service** | A general treatment or service page | Sub-services and specialist configurations | Content Manager → Service |
| **Service Specialist Config** | One specialist’s offer for one service, including price and duration | One specialist and one service | Content Manager → Service Specialist Config |
| **User** | Sign-in account for a specialist | One specialist profile | Users & Permissions → Users |
| **Availability Rule** | Usual weekly pattern and booking limits | One specialist and market | Content Manager → Availability Rule |
| **Availability Window** | Actual bookable hours on a specific date | One specialist; may refer to a rule | Admin → Schedule → Hours |
| **Availability Exception** | A day off or changed hours for one date | One specialist and market | Content Manager → Availability Exception |
| **Busy Block** | An outside commitment that makes part of the day unavailable | One specialist and market | Admin → Schedule → Block time |
| **Service Package** | A named bundle and its total price | One specialist, market and package items | Content Manager → Service Package |
| **Service Package Item** | One ordered service configuration inside a package | One package and one specialist configuration | Content Manager → Service Package Item |

The relationship in everyday terms is: **a specialist offers services; each offer is described by a configuration; the specialist’s dated working windows make times bookable; exceptions change a date; busy blocks remove time from the calendar; a package groups several of that specialist’s configurations.**

## Before you finish

- The specialist and service are published and active.
- Each offered service has its own active configuration with the right price and duration.
- The specialist is linked to the right market and services.
- The specialist’s login is linked to the right profile and has the **Authenticated** role.
- The schedule shows the correct local date and times, and future weeks have been opened where needed.
- Any time off or outside commitments appear on the calendar.
- Each package item points to a configuration belonging to the package’s specialist, and the package total is correct.

If a schedule change is refused, check the date, time and existing bookings. If the change could affect a booking, contact the platform support contact before making further edits.
