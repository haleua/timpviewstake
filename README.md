# Orem Utah Timpview Stake website

A lightweight, responsive starter site. Open `index.html` in a browser to review it. Edit the words and links in `index.html`, the visual styling in `styles.css`, and the mobile menu in `script.js`. The `assets` folder contains copies of images supplied in the Stake Newsletter folder. There is no build step or backend.

## Content and reference review

The Hillcrest example groups material under Living (parenting, Sunday School, youth, Primary, single adults, and preparedness), Caring (Relief Society, ministering, JustServe, and self-reliance), Inviting (gathering Israel, hope, and missionary guidance), and Uniting (temple and family history, indexing). This design retains those areas in a single resource directory, adds a clear welcome and visit path, and links to maintained resources rather than repeating dated lesson text. Its Church calendar link requires sign-in. The example also includes broadcasts, local leaders, ward times, and addresses; those Hillcrest-specific details are deliberately not carried over. Add Timpview-specific information only after it has been verified and approved for public posting.

The newsletter folder included a bulletin dated October 2022; its dated activities should not be represented as current. The site uses supplied photography, but image ownership and permission for public web use should be confirmed before publishing. Confirm that the meetinghouse and temple photographs are correctly identified, and review all wording and external links before launch. No private contact information or event details were assumed.

## Adobe and hosting handoff

These files are a static website, not an AEM package or an already instrumented Universal Editor project. They can be edited as code and hosted by a static web host. Simply copying them into AEM will not automatically make each section visually editable as AEM content.

For an AEM-first workflow, check the entitlement and environment available to you and choose an authoring model. Adobe Edge Delivery Services can use document-based authoring or AEM/Universal Editor; it integrates with the Adobe-managed CDN or your own CDN. A common route is to create a supported Edge Delivery project, recreate the content as authorable pages and blocks, and adapt this HTML/CSS and imagery to that project's conventions. Universal Editor integration also needs the editor library, a content connection, instrumentation, and component models appropriate to the selected backend. See:

- https://experienceleague.adobe.com/en/docs/experience-manager-cloud-service/content/edge-delivery/overview
- https://experienceleague.adobe.com/en/docs/experience-manager-cloud-service/content/implementing/using-cloud-manager/edge-delivery-sites/introduction-to-edge-delivery-services
- https://experienceleague.adobe.com/en/docs/experience-manager-cloud-service/content/implementing/developing/universal-editor/getting-started

If you prefer simple file hosting, upload `index.html`, `styles.css`, `script.js`, and `assets/` together to any static host. A domain registered with GoDaddy can be pointed to the chosen host through DNS; registration and hosting do not need to be with the same provider. Follow the selected provider's DNS and certificate instructions. Confirm Adobe employee entitlement and any applicable personal-use terms before choosing the AEM route.
