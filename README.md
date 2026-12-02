# Greenwick Police document centre

GitHub Pages workspace for incident reports, offence reports, witness statements, traffic reports, supplementary reports, arrest and search warrant applications, existing warrant records, BOLOs, missing-person bulletins, operational alerts and public safety alerts.

The responsive navy dashboard includes searchable offence categories, custom statutory references, catalogue JSON import/export, people and evidence registers, live preview and paginated A4 PDF downloads.

Report data stays in the browser. Saving is optional and uses one local saved-report slot. Export JSON drafts to retain multiple documents. Catalogue entries are saved separately on this device. This is not a server-backed case management system or a mechanism for issuing warrants or broadcasting alerts.

The expanded catalogue describes offences and incident classifications; it is not a verified list of enacted Greenwick legislation. Supply Greenwick's Acts and sections through catalogue management. Warrant applications are labelled APPLICATION ONLY; warrant records transcribe details from an existing signed original.

PDF export uses bundled jsPDF (MIT license). Characters outside its built-in font character set are substituted in the PDF; previews and JSON preserve original text.

Validation: dynamic templates, long multi-page PDF generation, warrant application labelling, draft save/load, catalogue entry and statute selection checked using jsdom and jsPDF.
