<table>
  <tr>
    <th> routes </th>
    <th> request </th>
    <th> result (will always contain status - a bool) </th>
  </tr>
  <tr>
    <td> VERIFY-TOKEN </td>
    <td> token </td>
    <td>  message </td>
  </tr>
  <tr>
    <td> REFRESH-TOKEN </td>
    <td> token </td>
    <td>  message, token </td>
  </tr>
  <tr>
    <td> REGISTER </td>
    <td> email, password </td>
    <td>  message </td>
  </tr>
  <tr>
    <td> LOGIN </td>
    <td> email, password </td>
    <td>  token, message</td>
  </tr>
  <tr>
    <td> RESET-PASSWORD </td>
    <td> email, password </td>
    <td>  message</td>
  </tr>
  <tr>
    <td> GET-LATEST-VALUE </td>
    <td> - </td>
    <td>  JSON:
      <br>Key:Value
      <br> &lt;currency name&gt;:&lt;currency value&gt;</td>
  </tr>
  <tr>
    <td> GET-GRAPH-VALUES </td>
    <td> currency, token </td>
    <td>  JSON</td>
  </tr>
</table>
