# Usage

---

## Generate PDF from Template

**POST** `/api/documents`

### Request Body
* `data`: Object containing template variables.
* `templateId` or `customTemplate`: Specify an existing template ID or provide a custom template.
* `pdfOptions` (optional): Object with PDF generation settings.

### Response
* PDF file

---

## Generate PDF from Raw HTML

**POST** `/api/documents/raw`

### Request Body
* `rawHtml`: HTML string to convert.
* `data` (optional): Object with variables for Handlebars templating.
* `pdfOptions` (optional): Object with PDF generation settings.

### Response
* PDF file

---

## Template Management

### List Templates
**GET** `/api/templates/list`

### Upload Template
**POST** `/api/templates/upload`
* **Content-Type**: `multipart/form-data`
* **Field**: `templateFile` (the template file itself)

### Delete Template
**DELETE** `/api/templates/delete`

### Request Body
* `templateName`: String, the name of the template to delete.

---

## Example Request

```bash
curl -X POST http://localhost:7070/api/documents \
  -H "Content-Type: application/json" \
  -d '{"templateId":"thermal-receipt","data":{"name":"John"}}' --output out.pdf