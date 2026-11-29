# Specialist Creation — Administrator Quick Checklist (v-2)

**Strapi 5.60 · Complete in order**

1. **Confirm the service exists.** If it is new, create it in **Content Manager → Service**, set **Is Active** on, then **Save** and **Publish**.
2. **Create the specialist.** In **Content Manager → Specialist → Create new entry**, enter the name, email and approved profile details. Select the correct **Market**, **Languages**, **Locations** and **Services**. Turn **Is Active** on. Save as a draft while the setup is completed.
3. **Create one configuration per offered service.** In **Content Manager → Service Specialist Config**, select the specialist and service; enter the customer-facing title, **Price** and **Duration**; turn **Is Active** on; then **Save** and **Publish**. Leave **Cal Event Type Id** empty.
4. **Set the booking rules.** In **Content Manager → Availability Rule**, create or confirm an active rule for the specialist. Enter its **Weekly Intervals** and set the correct **Timezone**, **Slot Interval Minutes**, **Minimum Notice Minutes** and **Booking Horizon Days**.
5. **Publish the specialist’s first available hours.** Publish the specialist profile, then immediately open **Admin → Schedule**, select the specialist, choose **Change hours**, enter the first week’s working times and select **Publish**. Add more future weeks if required. Saving an Availability Rule alone does not open bookable times.
6. **Check the customer setup.** Confirm that the specialist has at least one linked location, an active published service configuration, and published Availability Windows in the booking period. Check the customer-facing profile and confirm at least one time can be selected.
7. **Create the specialist login if needed.** In **Users & Permissions → Users**, add a user with the **Authenticated** role, set **Confirmed** on and **Blocked** off, and link the account to the specialist profile. This login is not required for customers to book.

**Ready when:** the profile is published and active, its service is published and active, the service configuration is published and active, the location is linked, and the first week’s hours are published. The profile appears in the client area on publication; customers can book once the working hours are published.

For field details and exception cases, see the [full administrator guide](ADMINISTRATOR-GUIDE-v-2.md).
