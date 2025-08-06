The [FSFE](https://fsfe.org/) provides some information and tools for licensing software: https://reuse.software/

With their `reuse` tool, the correct licensing of the project can be checked and with a given template adjusted.

Currently a file header looks like this:
```
# (c) NetKnights GmbH 2024,  https://netknights.it
#
# This code is free software; you can redistribute it and/or
# modify it under the terms of the GNU AFFERO GENERAL PUBLIC LICENSE
# as published by the Free Software Foundation; either
# version 3 of the License, or any later version.
#
# This code is distributed in the hope that it will be useful,
# but WITHOUT ANY WARRANTY; without even the implied warranty of
# MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE. See the
# GNU AFFERO GENERAL PUBLIC LICENSE for more details.
#
# You should have received a copy of the GNU Affero General Public
# License along with this program.  If not, see <http://www.gnu.org/licenses/>.
#
# SPDX-FileCopyrightText: 2024 User <user@email>
# SPDX-License-Identifier: AGPL-3.0-or-later
#
```
If we use this tool we should
1. Create a proper template for new files
2. Adjust all existing files to use the new template
   1. We would need to extract all editors of that file and add an appropriate copyright line
   2. In case the the file predates privacyIDEA we need to add a LSE/LinOTP copyright line
   3. Should we keep the edit history in some files (the reuse tool does not like to long headers, maybe we can move this below the license information)
   4. Should we add a general `SPDX-FileCopyrightText` line for privacyIDEA itself or keep the `(c) NetKnights GmbH` (which is not properly detected by `reuse`)

3. Think about generated files, documentation (images), external files (JS/CSS for the WebUI)