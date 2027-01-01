Keep the patch focused on the affected behavior. Follow surrounding PHP
style and reuse existing MODX permission and context APIs. Preserve
supported PHP versions and public interfaces. Include a focused PHPUnit
regression test under _build/test/Tests where applicable. For permission
changes, cover both a denied action and the corresponding authorized action.
List the test command and results, and identify any compatibility effects.
