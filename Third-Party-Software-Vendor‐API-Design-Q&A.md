From the file: Third Party Software Vendor-API Design Sessions-Action Register

item id: 202412041<br/>
asked date: 12/4/2024<br/>
question: In regards to the process for filers who need to fix validation errors, is there a validation check process before submitting?

Is the preview process intended to be used for this?

responder: Prime Vendor<br/>
response date: 12/18/2024<br/>
answer: The intent is to create a test filing capability that will allow for filings to be sent for processing.

This will allow for vendors/filers to receive a success or failure along with any errors that need to be corrected.

(ref. CARS-RQ-AP-0833)

rrk comment: This is usually called a “dry run.” A “test” is something different.
***

item id: 202412042<br/>
asked date: 12/4/2024<br/>
question: In regards to email notifications about the submission, does the vendor and the filer both receive an email?

Can the vendor have more than one email associated to the processing? Can a single user can have more than one notification email address?

responder: Prime Vendor<br/>
response date: 12/18/2024<br/>
answer: The system has requirements to send an email success or failure notifications to the primary and secondary email addresses of the filer.

(ref. CARS-RQ-AP-0827)

The system has the requirement to send notifications to all of a filing entity's linked registered users which includes the Third Party Software Vendor (ref. CARS-RQ-UN-0552). Since the system has the capability to store and send to multiple email addresses for a user, this can include the Third Party Software Vendor as well as the Filer if those primary and secondary email addresses are provided.
***

item id: 202412043<br/>
asked date: 12/4/2024<br/>
question: How are amendments handled? Customers might make multiple amendments.

How to track what they amended?

Is there an amendment number such as an amendment sequence number?

responder: Prime Vendor<br/>
response date: 12/18/2024<br/>
answer: The approach for managing amendments is that the system is amending the amendment.

The system would expect that the amendment will include the ID of the last accepted filing.
***

item id: 202412044<br/>
asked date: 12/4/2024<br/>
question: For Amendments, is the original (referenced) ID the submission ID, the report filing ID or some other ID? Will the original (referenced) ID be publicly available or do we have to track each report filing ID?

responder: Prime Vendor<br/>
response date: 12/18/2024<br/>
answer: Submission IDs are separate from Filing IDs. For an amendment to a filing, a new submission ID would returned. If the filing is accepted, a new Filing ID is generated. Amendments would reference back to the Filing ID of the filing being amended.

rrk comment: This is as it was in the legacy system. A filing id and an amendment id, and the data associated with each, were always part of the public record. Am I correct in assuming that all versions of a filing, including the initial filing and all amendments will be retrievable from the public API.
***

item id: 202412045<br/>
asked date: 12/4/2024<br/>
question: Some forms have a parent/child relationship? Should we even have independent endpoints for the child forms?

For example, a 640 would only ever exist as content within a 'parent' Form 635/645 document.

responder: Prime Vendor<br/>
response date: 12/18/2024<br/>
answer: [12/18/24] Currently under investigation. Discussing with SOS regarding requirement constraints. [1/7/2025] After discussion with SOS, we are pursuing a change to remove the requirement for independent endpoints for the child forms. Therefore, with this change, the child forms data would be available as a part of the parent form in the API. As an example, the 640 form data will be available to send with the 635 or 645 forms.

rrk comment: Updated 1/7/2025
***

item id: 202412046<br/>
asked date: 12/4/2024<br/>
question: In regards to unique identifiers, we will provide the guidelines around the use of unique identifiers that are provided by the vendors.

responder: Prime Vendor<br/>
response date: 12/18/2024<br/>
answer: The system will accept a universally unique identifier (UUID). This will allow for portability of data transferring between vendors/systems.
***

item id: 202412047<br/>
asked date: 12/4/2024<br/>
question: Have there been decisions made regarding how a filer may amend reports filed in current/old system once the new system is live? Is the plan to bring over all existing data into the new system? If so, will there be any way to reference older filings/contacts/transactions in order to amend in new system once it’s live?

responder: Prime Vendor<br/>
response date: 12/18/2024<br/>
answer: The plan is to bring over the data from the existing system into the new system. This includes placing that data into the new system structures that will be accessible and updatable by the online system and the APIs.
***

item id: 202412181<br/>
asked date: 12/18/2024<br/>
question: What is the filing timestamp based on?

Is it based on the submission or on acceptance of the filing?

responder: Prime Vendor<br/>
response date: 1/7/2025<br/>
answer: The filing timestamp in the system is based on when the filing is created and submitted. Similar to clicking the submit button and completing attestations in the online application, the API will apply the timestamp at the time that the data is submitted on the backend for processing.
***

item id: 202412182<br/>
asked date: 12/18/2024<br/>
question: If a filing has gone through validation and passed test filing, can this completed data be used for final submission without a need to resubmit?

responder: Prime Vendor<br/>
response date: 1/7/2025<br/>
answer: We were not planning to implement this feature to allow test filing data to be used for final submission. We'll log the request and review when we are implementing the test filing feature. It is important to note that there are some good reasons why we may not want to open up this capability. For example, this may open the system to data integrity issues if data is changed after the test filing was submitted and before the final submission is applied without it going through the full submission validation processing.
***

item id: 202412182<br/>
asked date: 12/18/2024<br/>
question: In reference to Item 202412044, will the filer IDs be made publicly available?

responder: Prime Vendor<br/>
response date: 1/7/2025<br/>
answer: The intention is to provide the filer IDs through the public website. In addition, we will be making filing information available as described in requirement RQ-DR-2290 - The API should expose the folowing: -information about the filing entities, the filings, and all reported transactions. -Entities are, but not limited to candidates, contributors, lobbyist, and committees. -Each of these enttities should have endpoints that would allow developers to search teh data with parameters specific to each data set.

rrk comment: This is as in the legacy system.
***

item id: 202412182<br/>
asked date: 12/18/2024<br/>
question: In reference to Item 202412044, will the filer IDs be made publicly available?

responder: Prime Vendor<br/>
response date: 1/7/2025<br/>
answer: The request data from the API testing by the responder: Prime Vendor can be made available to the Third Party Software Vendors. This request data may be useful as a reference but may require some adjustments to be useful by the Third Party Software Vendors if they are

looking to use this for their own testing.
***

item id: 202501081<br/>
asked date: 1/8/2025<br/>
question: As a follow-up to 202412042, will the system attach IDs to and store and allow retrieval of email messages that it has sent? If so, will these messages also show the data and time they were sent and the intended recipients. It would be ideal if messages could be retrievable by the vendor, and only the vendor, at any time.

I see that at least requirement number CARS-RQ-SA-0597 allows that the messages are kept. But I do not see it specified that they can be retrieved by the vendor.

responder: Prime Vendor<br/>
response date: 1/21/2025<br/>
answer: The system will assign IDs to the email message it sends out, and will store the messages in the database. The storage of the emails will include the intended recipients.

The retrieval of email messages is currently only available from within the Filer Portal to review after the emails have been sent. We currently do not have any requirements related to the retrieval of email messages via the API.
***

item id: 202501082<br/>
asked date: 1/8/2025<br/>
question: To clarify item 202412043, suppose I submit a filing which is 1000 lines long. If I have to add two lines for an amendment, how many lines do I send, 2 or 1002? If I am changing 10 lines of data in the original 1000 line submission, will I be able to submit just the 10 lines (assuming that I will be able to identify which 10 lines), or will one have to submit the 1000 lines again?

responder: Prime Vendor<br/>
response date: 1/21/2025<br/>
answer: All amendments will contain a complete, new submission that refers to the prior submission. The prior submission will be superseded, in full, by the amended submission.

In the case where 1000 lines are originally sent and two lines are added, you would need to send 1002 lines.

If you change 10 lines out of 1000, you would send all 1000 lines.
***

item id: 202501083<br/>
asked date: 1/8/2025<br/>
question: You mention UUIDs in item 202412046. Is your UUID the same as the UUID as specified in (web site) datatracker.ietf.org/doc/html/rfc9562 and, if so, can you add that specification reference to the documentation?

responder: Prime Vendor<br/>
response date: 1/21/2025<br/>
answer: The UUIDs that we are referencing are defined in the OpenAPI specs as (8-4-4-4-12 hex digits). You can find the definition of the UUID in the OpenAPI documentation here: https://spec.openapis.org/registry/format/uuid

The OpenAPI definition is based off of RFC4122, which can be found here: https://www.rfc-editor.org/rfc/rfc4122

Here is an example of a valid UUID that is built from this specification: "550e8400-e29b-41d4-a716-446655440000"

We will include a link to the the OpenAPI Specification in the externalDocs section for each form:

OpenAPI Specification https://github.com/OAI/OpenAPI-Specification/blob/main/versions/3.0.3.md
***

item id: 202501084<br/>
asked date: 1/8/2025<br/>
question: I see your response to item 202412047 and I believe your answer is yes. But. There are over 2.75 million CAL files in the legacy data. Will these records be retrievable via the public API as parsed into the format you are now documenting? Really?

If you end up not doing this, it may be helpful to just have an endpoint that will return the CAL file for the given submissions.

To give an example, if one looks at filing id 2935431, amendment number 1, one sees data from this filing in (at least) the following database dump files:
```
CVR2_CAMPAIGN_DISCLOSURE_CD.TSV
CVR3_VERIFICATION_INFO_CD.TSV
CVR_CAMPAIGN_DISCLOSURE_CD.TSV
EXPN_CD.TSV
FILER_FILINGS_CD.TSV
FILINGS_CD.TSV
HDR_CD.TSV
RCPT_CD.TSV
SMRY_CD.TSV
TEXT_MEMO_CD.TSV
```

But all of this data, as I understand it, came from one CAL Document submission. You could dump the contents of that file and this would be helpful. And less work. And you would not have to parse the contents of the legacy submissions.

responder: Prime Vendor<br/>
response date: 1/21/2025<br/>
answer: Yes, the Prime Vendor has requirements to bring over all of the data from the existing system into the new system including the data loaded from the CAL files into the legacy database.

The work on the public portal and any associated public APIs will occur in a future program increment.  The format that we are documenting here is specific to the Third Party Software Vendor filer API and separate from any work that may occur on the public interface.
***

item id: 202501085<br/>
asked date: 1/8/2025<br/>
question: To restate what I understand to be the intention of item 202412182:

(1) I might submit 1000 lines of data. (2) the system could say “submission ABC01 NOT VALID”. (3) I may fix the data and now there is 1002 lines of data and I can submit this. (4) The system might then say: “Submission ABC02 NOT VALID”. (5) I might fix the data again and now there would be 1004 lines of data and I can submit this. (6) The system might say: “Submission ABC03 VALID”. (7) I could then say: “Submission ABC03 SUBMIT”.

And that might be all that I have to do.

If I have to submit the 1004 lines again, that would be a source of error. If you identify the submission and declare it to be valid, the least error-prone method of submitting would be for me to say “<Identifier> SUBMIT”. Also, the vendor should also be able to say something like “Submission ABC03 DUMP” and receive, from the SoS, the contents of that submission. This would be the simplest way to  allow us all to be confident that the SoS was able to read and properly process what was sent and that the data that the SoS determined to be valid was used in the submission.

Is there a way that we can vote for this feature?

FYI, I see that requirement CARS-RQ-GL-0062 says "The solution must allow a Registered User to cancel entered data before it is submitted." So, if a user is able to cancel entered data before it is submitted, then uploading the data and submitting the data must be separate steps. Yes?

responder: Prime Vendor<br/>
response date: 1/21/2025<br/>
answer: There are two distinct submission endpoints. One for test submissions to validate the payload, and one for the actual submissions to enter the payload into the system for processing.

For the test endpoint, you can submit multiple times until you have a valid submission payload. For the actual submission endpoint, the payload that you have validated via the test endpoint can be submitted for processing. Once you submit to the actual submission endpoint, if it passes, it will be immediately submitted for processing.

In the example that was presented, if using the actual endpoint and not the test endpoint in steps 1 through 6, there would not need to be a Step 7 as the last submission would be finalized.  In the example that was presented, If using the test endpoint was used for steps 1 through 6 and then the data is submitted into the actual endpoint for step 7, then this would be correct.

Thank you for your feedback on a feature to allow retrieving the content of the submission as a data dump. There is currently no requirement for this. The responder: Prime Vendor will need to consult with the SOS regarding the ask for this feature.

The Filer API does not have the capability to be cancelled once it is submitted for processing. The CARS-RQ-GL-0062 requirement is a Filer Portal user interface requirement and is not related to API submissions.
***

item id: 202501086<br/>
asked date: 1/8/2025<br/>
question: Will the format of the text and other elements of the data be specified?

If the transport format is to be JSON, will your requirements for submission from users specify that the data must follow (web site) datatracker.ietf.org/doc/html/rfc7159 ?

Will the data formats as described in the “Notes About Certain Field Types” be kept in the new standard? They do not yet appear in the YAML files.

responder: Prime Vendor<br/>
response date: 1/21/2025<br/>
answer: The formatting of the text and other data types are specified in the OpenAPI Specification as found here: https://github.com/OAI/OpenAPI-Specification/blob/main/versions/3.0.3.md#data-types

In our OpenAPI Specs for the individual data payloads, we define our requests and responses based upon the OpenAPI specifications which incorporates RFC 7159, among others.

The new standard follows the OpenAPI data structure and data formatting. The data and formatting in the Cal File specifications do not apply to thiification/versions/3.0.3.md at main · OAI/OpenAPI-Specification · GitHubs new API specification.

Under the OpenAPI Specification, data structures (objects, arrays, and primitive types) are explicitly defined in the YAML or JSON descriptions using OpenAPI Schema Objects. These definitions specify the data type, structure, format (if applicable), and any additional constraints (e.g., `maxLength`, `pattern`, etc.). This ensures that both text-based and numeric fields have well-defined validation criteria.






