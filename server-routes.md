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
    <td>  message </td>
  </tr>
  <tr>
    <td> GET-LATEST-VALUE </td>
    <td> - </td>
    <td>  JSON:
      <br> contains 3 JSONs:
      <br>
      <ol>
        <li> currencies: has current values of all currencies </li>
        <li> volatility: has volatility of all currencies </li>
        <li> changes: last change in the currency
      </ol>
      They all have the following Key:Value format:
      <br> &lt;currency name&gt;:&lt;currency value&gt;</td>
  </tr>
  <tr>
    <td> GET-GRAPH-VALUES </td>
    <td> currency, token </td>
    <td>  JSON</td>
  </tr>
  <tr>
    <td>GET-USER </td>
    <td> token </td>
    <td>  JSON </td>
  </tr>
  <tr>
    <td> trade </td>
    <td> JSON of JSONs (you know about it kunal keygen) </td>
    <td>  message </td>
  </tr>
  <tr>
    <td>UPDATE-THINGS </td>
    <td> min, checkForCycles </td>
    <td>  min, checkForCycles </td>
  </tr>
  <tr>
    <td> VERIFY-TRADE </td>
    <td> token, email, currA, currB, amt </td>
    <td>  status, message </td>
  </tr>
</table>
