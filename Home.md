APIs descriptions



### Dependencies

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
<td><code>/mvn/packages/{pkg}/{pkg_ver}/deps</code></td>
<td><code>GET</code></td>
<td>—</td>
<td><code>limit</code>: <code>integer</code>, <code>offset</code>: <code>integer</code>, <code>artifactRepository</code>: <code>text</code>, <code>releaseDate</code>: <code>long</code></td>
<td><ul><li><code>200</code>: OK</li><li><code>400</code>: Invalid limit value</li><li><code>400</code>: Invalid offset value</li><li><code>404</code>: Package not found</li><li><code>404</code>: Package version not found</li></ul></td>
<td>
<code>
[
	{
		"package_version_id": bigint,
		"dependency_id": bigint,
		"version_range": [
			text
		],
		"metadata": json
	}
]
</code>
</td>
</tr>
</tbody>
</table>


