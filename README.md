# n8n Form Submission Workflow

A dedicated n8n workflow designed to handle scholarship eligibility form submissions. This workflow automates the process of evaluating applications based on marks, notifying applicants via Gmail, and logging data into Google Sheets.

## 🚀 Features

- **Automated Trigger**: Starts instantly upon form submission.
- **Dynamic Data Processing**: Concatenates names and formats mobile numbers automatically.
- **Smart Logic**: 
  - Applicants with **marks > 85** are immediately notified of their eligibility.
  - Applicants with **marks between 80 and 84** are placed on a waitlist.
  - Others receive a notification regarding their non-eligibility.
- **Google Sheets Integration**: Automatically logs eligible and waitlisted candidates into separate sheets.
- **Professional Email Notifications**: Sends tailored responses using Gmail OAuth2.

## 🛠️ Prerequisites

To use this workflow, you will need:
- An [n8n](https://n8n.io/) instance.
- A Google Cloud Project with the following APIs enabled:
  - Gmail API
  - Google Sheets API
- Configured Credentials in n8n for:
  - `Gmail account` (OAuth2)
  - `Google Sheets account` (OAuth2)

## 📦 Installation

1. **Clone the Repository**:
   ```bash
   git clone https://github.com/DarkTeja/n8n-formsubmission.git
   ```
2. **Import into n8n**:
   - Open your n8n dashboard.
   - Click on **Workflows** > **Add Workflow** > **Import from File**.
   - Select the `formsubmission.json` file from this repository.
3. **Configure Credentials**:
   - Update the Gmail and Google Sheets nodes with your own OAuth2 credentials.
4. **Set Up Google Sheets**:
   - Create a Google Sheet and update the `Document ID` in the **Append row in sheet** nodes.
   - You can use the `.env.example` file as a reference for your local setup.

## 📄 Environment Configuration

Ensure you have a `.env` file (see `.env.example`) to manage your specific identifiers:
```env
GOOGLE_SHEET_ID=your_google_sheet_id_here
```

## 🤝 Contributing

Contributions are welcome! Feel free to open an issue or submit a pull request if you have suggestions for improvements.

## 📜 License

This project is licensed under the MIT License - see the LICENSE file for details.
