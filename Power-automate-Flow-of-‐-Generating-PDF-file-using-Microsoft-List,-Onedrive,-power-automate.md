In this article, we will explore how to use Power Automate in conjunction with Microsoft Lists and OneDrive to automate the process of generating IT equipment allocation forms. This approach involves creating a user-friendly form on Microsoft Lists, automatically triggering a Power Automate flow when an item is created or modified in SharePoint, and generating a PDF file stored in a specified OneDrive folder when a specific column's status is "Yes."

Step 1: Creating the Form on Microsoft Lists

Firstly, we will create a form on Microsoft Lists to capture information related to IT equipment allocation. This form may include fields like the user's name, allocated equipment, allocation date, and more. Whenever a new item is created or an existing item is modified in this form, the Power Automate flow will be triggered.

Step 2: Setting Up the Flow on Power Automate

In Power Automate, we will create a new flow using the "When an item is created or modified in SharePoint" trigger. This trigger will monitor any changes or creations of items in the form on Microsoft Lists.

Step 3: Checking the Column Status

After triggering the flow, we will add a condition to check the status of the specified column in the form. For instance, if we have a column named "Allocation Status," and the status is "Yes," the flow will proceed to generate the PDF file.

Step 4: Generating the PDF File

Once the status is confirmed as "Yes," we will use Power Automate to automatically generate the PDF file, incorporating the information entered in the Microsoft Lists form. You can customize the PDF file template to include IT equipment allocation details such as the user's name, allocated equipment, allocation date, etc.

Step 5: Storing the PDF File on OneDrive

Finally, the generated PDF file will be stored in a specified folder on OneDrive, making it easily accessible and shareable with relevant stakeholders.

![Power automate Flow - MS list](https://github.com/AsaadBLK/PowerPlatform/assets/18003300/4bdc23a9-2a72-4f60-a40c-40bd69a754f8)

![Power automate Flow - Generate pdf file](https://github.com/AsaadBLK/PowerPlatform/assets/18003300/41a16478-3d54-4a84-bc81-1a31a7bca8fa)

![File Path](https://github.com/AsaadBLK/PowerPlatform/assets/18003300/e28a6df1-6a69-4a6b-bf85-8f0192af5be9)

![Final file result](https://github.com/AsaadBLK/PowerPlatform/assets/18003300/72554fa2-d25f-4cb6-af5f-f67b22815c7d)


Conclusion:

By leveraging Power Automate in combination with Microsoft Lists and OneDrive, we successfully automated the process of generating IT equipment allocation forms. This automated flow saves time, prevents human errors, and enhances the efficiency of the IT equipment allocation process within our organization. Integrating these Microsoft tools offers a powerful solution for automating various business processes and unleashing the potential of intelligent automation.