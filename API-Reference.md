# API Reference

## Health Check
- `GET /api/health`

## Generate PDF
- `POST /api/documents`
  - Body: `{ data, templateId/customTemplate, pdfOptions, ... }`

## Generate PDF from Raw HTML
- `POST /api/documents/raw`
  - Body: `{ rawHtml, data, pdfOptions, ... }`

## Test PDF Generation
- `GET /api/documents/test`

## Template Management
- `GET /api/templates/list`
- `POST /api/templates/upload`
- `DELETE /api/templates/delete`