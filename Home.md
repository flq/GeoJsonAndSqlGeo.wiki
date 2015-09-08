# FAQ

## I am using your library together with Dapper but get a horrific error message with regard to some Type not being equivalent to another

The Sql Data types library used may not be compatible to the one used by Dapper - you can add the following binding redirect to your nearest application config `assemblyBinding` section:

```xml
<dependentAssembly>
  <!-- Dapper uses type from the GAC, we use a newer type -->
  <assemblyIdentity name="Microsoft.SqlServer.Types" publicKeyToken="89845dcd8080cc91" culture="neutral" />
  <bindingRedirect oldVersion="10.0.0.0" newVersion="11.0.0.0" />
</dependentAssembly>
```