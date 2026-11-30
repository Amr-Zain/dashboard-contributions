# Forms and fields

Choose controls from the user's interaction and the persisted value. Match the
project's actual renderer names, value types, and supported variants.

## Control decisions

| Control                        | Use when                                                                        | Check                                                                                                                    |
| ------------------------------ | ------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------ |
| Text or identifier             | Short text, codes, account references, values with leading zeros                | Trim and normalize according to the contract. Keep identifiers as strings.                                               |
| Textarea                       | Plain notes or descriptions that wrap                                           | Apply visible limits and retain line breaks on read.                                                                     |
| Email, URL, phone, or password | The input has a known format or needs a specific keyboard or visibility control | Match backend format. For phone, preserve country code and national number. Keep credential creation and reset explicit. |
| OTP or code slots              | A user enters a verification code                                               | Support paste and the expected length. Resend and expiry belong to the verification workflow.                            |
| Numeric                        | Counts, limits, and quantities that participate in arithmetic                   | Set permitted range and precision. Preserve zero and use the API's exact decimal representation for money.               |
| Currency or percentage         | A number's unit changes interpretation                                          | Put the unit in the label or control. Confirm decimal versus minor units and percentage scale.                           |
| Native select or menu          | One option from a short, known set with limited space                           | Show an explicit empty choice if optional. Preserve scalar type and disabled values when appropriate.                    |
| Radio group                    | A few mutually exclusive options need to remain visible                         | Use labels that make differences clear. Give the group a label.                                                          |
| Checkbox or checkbox group     | Explicit acknowledgement or several choices from a short set                    | Validate consent as true where required. Distinguish unchecked, unset, and an empty collection.                          |
| Switch                         | A reversible binary preference                                                  | Make clear whether it saves immediately or with the rest of the form. Revert or explain failed immediate saves.          |
| Combobox or remote lookup      | One choice from a large or searchable set                                       | Store its ID. Resolve the saved label even when it is outside the current options page.                                  |
| Multi-select                   | Several relationships from a larger set                                         | Make selected items removable and visible. Define disabled, fixed, and select-all semantics.                             |
| Permissions picker             | Several capabilities with groups or dependencies                                | Use backend-defined permissions and dependencies. Verify what bulk selection applies to.                                 |
| Date, time, or datetime        | The backend stores a calendar day, time of day, or timestamp                    | Preserve precision and timezone semantics. Use explicit rules for past dates and bounds.                                 |
| Date range or multiple dates   | A reporting interval or independent selected days                               | Confirm inclusive endpoints, partial ranges, and boundary serialization.                                                 |
| Slider or range                | Approximate selection on a bounded scale                                        | Show the current value and units. Provide keyboard operation or direct entry when precision matters.                     |
| Color or map control           | The stored value is a color or coordinate                                       | Support precise entry and validation where users need it. Provide readable alternatives for color meaning.               |
| Rich text                      | Content legitimately requires formatting                                        | Define the stored format, sanitize output, and handle editor-specific empty values.                                      |
| Localized field                | The same concept has independently editable translations                        | Follow locale keys, required languages, direction, and fallback behavior individually.                                   |
| File, image, or media upload   | A record accepts attachments or assets                                          | Validate count, size, and type. Follow the transport's token or file contract.                                           |
| Repeatable group or object     | One save owns ordered nested rows or structured values                          | Preserve persisted row IDs and order. Handle indexed errors, deletion, and stable keys.                                  |
| Hidden or custom               | A submitted derived value or a domain interaction needs special handling        | Keep authorization in the server. Custom fields need labels, accessibility, validation, and a clear value shape.         |

## Choose the surface

Use a short dialog for a focused contextual action. Use a detail-adjacent
drawer or sheet when the user needs reference context. Use a dedicated page for
large edits, deep links, or drafts. Group fields by task with sections or tabs.
Use a wizard where steps have dependencies or a meaningful sequence.

For conditional fields, define whether hidden values should be retained,
cleared, or omitted. For dependent lookups, cancel stale requests, clear invalid
children, and preserve a valid saved selection during hydration. Expose loading,
empty options, and retry states distinctly.

## Trace create and edit separately

Start with the backend shape and trace four seams:

1. Create defaults and edit hydration. Translate API values to control values
   exactly once. Keep saved relationships and attachments visible.
2. Client validation. Put errors near inputs and ensure users can reach errors
   inside sections, tabs, repeaters, or other locales.
3. Update mapping. Preserve distinctions between omission and explicit clears.
   Treat false, zero, and leading zeros as meaningful. Map nested values in the
   adapter and keep labels outside identifier payloads.
4. Submission and recovery. Map backend field errors, lock repeated submissions
   while pending, retain edits on failure, and clear the draft on success according
   to the host's behavior.

For an image edit, a useful contract model is **retain existing / replace /
remove**. Unchanged media can be represented by omission when the API specifies
it. Replacement can use a returned upload token. Removal can use null or a
dedicated command if the API exposes it. Exercise all supported paths and confirm
what happens if upload succeeds and the record save fails.
