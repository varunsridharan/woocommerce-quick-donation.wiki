# WordPress Environment
<p>This section provides general information about your site, your WordPress installation, and the features you have enabled.</p>
<table>
<thead>
<tr>
<th class="header">Field Name</th>
<th class="header">Description</th>
<th class="header">Example</th>
</tr>
</thead>
<tbody>
<tr>
<td><strong>Home URL</strong></td>
<td>The URL of your site’s homepage.</td>
<td>http://example.com</td>
</tr>
<tr>
<td><strong>Site URL</strong></td>
<td>The root URL of your site.</td>
<td>http://example.com</td>
</tr>
<tr>
<td><strong>WC Version</strong></td>
<td>The version of WooCommerce installed on your site.</td>
<td>2.3.8</td>
</tr>
<tr>
<td><strong>WC Database Version</strong></td>
<td>The version of WooCommerce that the database is formatted for. This should be the same as your WooCommerce Version.</td>
<td>2.3.8</td>
</tr>
<tr>
<td><strong>Log Directory Writable</strong></td>
<td>Whether the WooCommerce log directory is writable, and the location</td>
<td><code>/srv/www/wp-content/uploads/wc-logs/</code></td>
</tr>
<tr>
<td><strong>WP Version</strong></td>
<td>The version of WordPress installed on your site.</td>
<td>4.2.2</td>
</tr>
<tr>
<td><strong>WP Multisite Enabled</strong></td>
<td>Whether or not you have WordPress Multisite enabled.</td>
<td>No</td>
</tr>
<tr>
<td><strong>WP Memory Limit</strong></td>
<td>The maximum amount of memory (RAM) that your site can use at one time. <a href="http://docs.woothemes.com/document/increasing-the-wordpress-memory-limit/">Learn how to increase this limit here.</a></td>
<td>96MB</td>
</tr>
<tr>
<td><strong>WP Debug Mode</strong></td>
<td>Displays whether or not WordPress is in Debug Mode.</td>
<td>No</td>
</tr>
<tr>
<td><strong>Language</strong></td>
<td>The current language used by WordPress. Default = English</td>
<td>en_US</td>
</tr>
</tbody>
</table>


***


<h2 id="section-2">Server Environment <a title="Back to top" class="woodocs-top-link" href="#doc-title">↑ Back to Top</a></h2>
<p>This section provides general information about your server.</p>
<table>
<thead>
<tr>
<th class="header">Field Name</th>
<th class="header">Description</th>
<th class="header">Example</th>
</tr>
</thead>
<tbody>
<tr>
<td><strong>Server Info</strong></td>
<td>Information about the web server that is currently hosting your site.</td>
<td>Apache/2.4.7 (Win32) OpenSSL/1.0.1e PHP/5.5.9</td>
</tr>
<tr>
<td><strong>PHP Version</strong></td>
<td>The version of PHP installed on your hosting server.</td>
<td>5.5.6</td>
</tr>
<tr>
<td><strong>PHP Post Max Size</strong></td>
<td>The largest filesize that can be contained in one post.</td>
<td>12MB</td>
</tr>
<tr>
<td><strong>PHP Time Limit</strong></td>
<td>The amount of time (in seconds) that your site will spend on a single operation before timing out (to avoid server lockups)</td>
<td>60</td>
</tr>
<tr>
<td><strong>PHP Max Input Vars</strong></td>
<td>The maximum number of variables your server can use for a single function to avoid overloads.</td>
<td>1000</td>
</tr>
<tr>
<td><strong>SUHOSIN Installed</strong></td>
<td style="margin-bottom: -1em;">Suhosin is an advanced protection system for PHP installations. It was designed to protect your servers on the one hand against a number of well known problems in PHP applications and on the other hand against potential unknown vulnerabilities within these applications or the PHP core itself.If enabled on your server, Suhosin may need to be configured to increase its data submission limits. <a href="http://docs.woothemes.com/document/problems-with-large-amounts-of-data-not-saving-variations-rates-etc/">http://docs.woothemes.com/document/problems-with-large-amounts-of-data-not-saving-variations-rates-etc/</a></td>
<td>No</td>
</tr>
<tr>
<td><strong>MySQL Version</strong></td>
<td>The version of MySQL installed on your hosting server.</td>
<td>5.6.16</td>
</tr>
<tr>
<td><strong>WP Max Upload Size</strong></td>
<td>The largest filesize that can be uploaded to your WordPress installation.</td>
<td>12MB</td>
</tr>
<tr>
<td><strong>Timezone is UTC</strong></td>
<td>Whether the timezone for your server is UTC.</td>
<td>√</td>
</tr>
<tr>
<td><strong>fsockopen/cURL</strong></td>
<td>Payment gateways can use cURL to communicate with remote servers to authorize payments, other plugins may also use it when communicating with remote services.</td>
<td>Your server has fsockopen and cURL enabled.</td>
</tr>
<tr>
<td><strong>SOAP Client</strong></td>
<td>Some webservices like shipping use SOAP to get information from remote servers, for example, live shipping quotes from FedEx require SOAP to be installed.</td>
<td>√</td>
</tr>
<tr>
<td><strong>DOMDocument</strong></td>
<td>HTML/Multipart Emails use DOMDocument to generate inline CSS in templates.</td>
<td>√</td>
</tr>
<tr>
<td><strong>GZip</strong></td>
<td>GZip (gzopen) is used to open the GEOIP database from MaxMind.</td>
<td>√</td>
</tr>
<tr>
<td><strong>Remote Post</strong></td>
<td>PayPal uses this method of communicating when sending back transaction information. <a href="http://codex.wordpress.org/Function_Reference/wp_remote_post">See the wp_remote_post Codex page for more information.</a></td>
<td>√</td>
</tr>
<tr>
<td><strong>Remote Get</strong></td>
<td>WooCommerce plugins may use this method of communication when checking for updates.</td>
<td>√</td>
</tr>
</tbody>
</table>