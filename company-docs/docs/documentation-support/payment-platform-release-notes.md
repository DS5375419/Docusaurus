---
title: Digital Payments Platform — Release 2.4.0
description: Fictional sample release notes showing a consistent release communication format.
sidebar_position: 2
tags: [release-notes, payments, version-2.4.0]
---

# Digital Payments Platform — Release 2.4.0

<small>Sample release | 12 December 2026 | Status: Released</small>

## Release summary

Release 2.4.0 introduces improvements to transaction search, reconciliation exports and operational visibility. It also addresses selected defects reported by users.

## What's new

### Saved transaction filters

Users can save frequently used transaction search criteria and reuse them in later sessions. Saved filters are private to the user unless the deployment supports shared filters.

### Reconciliation export summary

The export screen now displays a summary of selected records and the applied date range before the file is generated.

## Enhancements

- Transaction search now supports an additional provider reference field.
- Status labels have been made more consistent across transaction views.
- Long-running exports provide clearer progress feedback.
- Validation messages now identify the field requiring attention.

## Bug fixes

- Fixed an issue where a date filter could be retained after changing merchant context.
- Corrected a display issue affecting transactions with high-precision decimal amounts.
- Improved handling of empty provider reference values in export files.

## Known limitations

- Export generation time may vary with record volume.
- Saved filters may not be available in all user roles.
- Provider response timing remains outside the platform's direct control.

## Upgrade considerations

1. Review the deployment-specific release checklist.
2. Confirm that any customized reports are compatible with the updated export fields.
3. Validate representative transaction searches after deployment.
4. Confirm user permissions for saved filters.

## Compatibility

Compatibility must be confirmed for each deployment, including supported browsers, integrations and any customer-specific extensions. Consult the implementation team before upgrading a production environment.

## Support

When reporting an issue, include the release number, environment, approximate occurrence time, affected function and a sanitized reference. Do not attach credentials or unnecessary personal data.

## Related resources

- [Payment Processing User Guide](payment-processing-user-guide.md)
- [Digital Payments Platform](../products-solutions/digital-payments-platform.md)
