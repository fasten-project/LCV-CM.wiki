



### LCV REST APIs descriptions

<table>
<thead>
<tr>
<th align="center">Done</th>
<th>Resource</th>
<th>Method</th>
<th>Req. body</th>
<th>Query params</th>
<th>Response codes</th>
<th>Response body</th>
</tr>
</thead>
<tbody>
<tr>
<td align="center">&#x2705;<br/><sub>Missing:<br/> <a href="https://github.com/fasten-project/fasten/issues/89">tests</a></sub></td>
<td><code>/LicenseInputFlag</code></td>
<td><code>POST</code></td>
<td>—</td>
<td><code>InboundLicenses</code>: <code>[String]</code>, <code>OutboundLicense</code>: <code>String</code>,
<td><ul><li><code>200</code>: OK</li><li><code>400</code>: Invalid limit value</li><li><code>400</code>: Invalid offset value</li><li><code>404</code>: Package not found</li><li><code>404</code>: Package version not found</li></ul></td>
<td>
<code>
True / False / DUC </code>
</td>
</tr>
<tr>
<td align="center">&#x2705;<br/><sub>Missing:<br/> <a href="https://github.com/fasten-project/fasten/issues/89">tests</a></sub></td>
<td><code>/LicenseInput</code></td>
<td><code>POST</code></td>
<td>—</td>
<td><code>InboundLicenses</code>: <code>[String]</code>, <code>OutboundLicense</code>: <code>String</code>,
<td><ul><li><code>200</code>: OK</li><li><code>400</code>: Invalid limit value</li><li><code>400</code>: Invalid offset value</li><li><code>404</code>: Package not found</li><li><code>404</code>: Package version not found</li></ul></td>
<td>
<code>
verbose log </code>
</td>
</tr>
<tr>
<td align="center">&#x2705;<br/><sub>Missing:<br/> <a href="https://github.com/fasten-project/fasten/issues/89">tests</a></sub></td>
<td><code>/LicenseInputSPDXFlag</code></td>
<td><code>POST</code></td>
<td>—</td>
<td><code>InboundLicenses</code>: <code>[String]</code>, <code>OutboundLicense</code>: <code>String</code>,
<td><ul><li><code>200</code>: OK</li><li><code>400</code>: Invalid limit value</li><li><code>400</code>: Invalid offset value</li><li><code>404</code>: Package not found</li><li><code>404</code>: Package version not found</li></ul></td>
<td>
<code>
True / False / DUC </code>
</td>
</tr>
</tbody>
</table>


