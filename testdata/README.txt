Test data fixtures
==================

Run the program from the repository root and pass one fixture directory:

    .\smart_campus.exe testdata\validation
    .\smart_campus.exe testdata\collision
    .\smart_campus.exe testdata\empty-tree
    .\smart_campus.exe testdata\empty-facilities
    .\smart_campus.exe testdata\empty-campus
    .\smart_campus.exe testdata\root-only
    .\smart_campus.exe testdata\unknown-parent
    .\smart_campus.exe testdata\department-validation
    .\smart_campus.exe testdata\graph-components
    .\smart_campus.exe testdata\missing-facilities
    .\smart_campus.exe testdata\missing-departments

On Unix-like shells, use ./smart_campus and forward-slash paths.

Fixture coverage
----------------
validation:
  Padded and case-variant building names, a building name containing '|',
  duplicate/reversed/unknown/malformed/self connections, duplicate and invalid
  facility IDs, unknown facility buildings, and malformed facility fields.
  This fixture is intentionally useful for detecting unsupported validation.

collision:
  F009 and F010 map to the same bucket at capacity 11. A lowercase duplicate
  F009 checks that duplicate records do not increase collision count.

empty-tree:
  Empty department data; use menu option 9 to add the first department and
  verify that no parent prompt is shown.

empty-facilities:
  Empty facility database; use menu option 16 to test the empty category report.

empty-campus:
  Empty buildings, connections, facilities, and departments. Exercise empty
  graph/tree reports and the facility category report.

root-only:
  One department root; search it and run hierarchy, traversals, and statistics.

unknown-parent:
  A valid department root followed by a department whose parent does not exist.

department-validation:
  Department records include a child before the root, case-insensitive
  duplicates, an unknown parent, multiple roots, malformed rows, empty fields,
  and names with significant internal spaces.

graph-components:
  Three connected components: one component of three buildings, one of two,
  and isolated Island Hall. Use options 5 and 17 to exercise reachability and
  component reporting.

missing-facilities:
  Intentionally omits facilities.txt to verify missing-file handling.

missing-departments:
  Intentionally omits departments.txt to verify missing-file handling.
