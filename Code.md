function Request-Rest{    
    [CmdletBinding()]
    PARAM (
        [Parameter(Mandatory=$False)]
        [String]$Metadata,
        
        [Parameter(Mandatory=$true)]
        [String] $URL,

        [Parameter(Mandatory=$False)]
        [Switch]$listUpdate,

        [Parameter(Mandatory=$False)]
        [String]$RequestDigest,
    
        [Parameter(Mandatory=$false)]
        [System.Net.NetworkCredential] $credentials,
                
        [Parameter(Mandatory=$false)]
        [String] $UserAgent = "PowerShell API Client",
        
        [Parameter(Mandatory=$false)]
        [Switch] $JSON,
        
        [Parameter(Mandatory=$false)]
        [Switch] $Raw
    )
    #Create a URI instance since the HttpWebRequest.Create Method will escape the URL by default.   
    #$URL = Fix-Url $Url
    $URI = New-Object System.Uri($URL,$true)   

    #Create a request object using the URI   
    $request = [System.Net.HttpWebRequest]::Create($URI)   
    
    #Build up a nice User Agent   
    $request.UserAgent = $(   
        "{0} (PowerShell {1}; .NET CLR {2}; {3})" -f $UserAgent, $(if($Host.Version){$Host.Version}else{"1.0"}),  
        [Environment]::Version,  
        [Environment]::OSVersion.ToString().Replace("Microsoft Windows ", "Win")  
        )

    if ($credentials -eq $null)
    {
        $request.UseDefaultCredentials = $true
    }
    else
    {
        $request.Credentials = $credentials
    }

    $request.Headers.Add("X-FORMS_BASED_AUTH_ACCEPTED", "f")

    #Request Method
    $request.Method = "GET"

    #Headers
    if($listUpdate)
    {
        $request.Headers.Add("X-RequestDigest", $RequestDigest)
        $request.Headers.Add("If-Match", "*")
        $request.Headers.Add("X-HTTP-Method", "MERGE")
            
        $request.ContentType = "application/json;odata=verbose"
        $request.Accept = "application/json;odata=verbose"
    }

    #Request Body
    if($Metadata) {  
        $Body = [byte[]][char[]]$Metadata   
        $request.ContentLength = $Body.Length 

        $stream = $request.GetRequestStream()
        $stream.Write($Body, 0, $Body.Length)
    }
    else {
        $request.ContentLength = 0
    }


    try
    {
        [System.Net.HttpWebResponse] $response = [System.Net.HttpWebResponse] $request.GetResponse()
    }
    catch
    {
            Throw "Exception occurred in $($MyInvocation.MyCommand): `n$($_.Exception.Message)"
    }
    
    $reader = [IO.StreamReader] $response.GetResponseStream()  

    if (($PSBoundParameters.ContainsKey('JSON')) -or ($PSBoundParameters.ContainsKey('Raw')))
    {
        $output = $reader.ReadToEnd()  
    }
    else
    {
        $output = $reader.ReadToEnd()  
    }
    
    $reader.Close()  

    if($output.StartsWith("<?xml"))
    {
        [xml]$outputXML = [xml]$output
    }
    else
    {
        [xml]$outputXML = [xml] ("<xml>" + $output + "</xml>")
    }

    Write-Output $outputXML 

    $response.Close()
}

//Get Password from Database
$SqlConnection = New-Object System.Data.SqlClient.SqlConnection
$SqlConnection.ConnectionString = "Server=ken-dev-bi002;Database=NSC;Integrated Security=True"
$SqlCmd = New-Object System.Data.SqlClient.SqlCommand
$SqlCmd.CommandText = "select password from NSC.dbo.Credentials where username like 'haloguest'"

$SqlCmd.Connection = $SqlConnection
$SqlAdapter = New-Object System.Data.SqlClient.SqlDataAdapter
$SqlAdapter.SelectCommand = $SqlCmd
$DataSet = New-Object System.Data.DataSet
$SqlAdapter.Fill($DataSet)
$SqlConnection.Close()
$pass = $DataSet.Tables[0].Rows[0][0]

//Get Key from Database
$SqlConnection = New-Object System.Data.SqlClient.SqlConnection
$SqlConnection.ConnectionString = "Server=ken-dev-bi002;Database=NSC;Integrated Security=True"
$SqlCmd = New-Object System.Data.SqlClient.SqlCommand
$SqlCmd.CommandText = "SELECT [Key] from NSC.dbo.[Key]"

$SqlCmd.Connection = $SqlConnection
$SqlAdapter = New-Object System.Data.SqlClient.SqlDataAdapter
$SqlAdapter.SelectCommand = $SqlCmd
$DataSet = New-Object System.Data.DataSet
$SqlAdapter.Fill($DataSet)
$SqlConnection.Close()
$KeyArray = $DataSet.Tables[0].Rows[0][0]

[int[]]$KeyTrue = $KeyArray.Split("{,}")


//Decrypt password from DB
$encryptedpwdFromDB = $pass #String retrieved from database

//Decrypt key 
$key= $KeyTrue #Key Array retrieved from database
    
//Convert the password to plain text
$secPasswd = $encryptedpwdFromDB | ConvertTo-SecureString -key $key | ForEach-Object {[Runtime.InteropServices.Marshal]::PtrToStringAuto([Runtime.InteropServices.Marshal]::SecureStringToBSTR($_))}
//Saves Credentials as a PSCredential object
$username = "haloguest"	
$myCreds = New-Object System.Management.Automation.PSCredential( $username,($secPasswd | ConvertTo-SecureString -AsPlainText -Force))

//HTTP Request to Rest API

$uri = "https://aaronsdev.service-now.com/api/now/table/sys_user?sysparm_limit=100000&sysparm_exclude_reference_link=true"

Request-Rest -URL $uri -credentials $myCreds -OutFile "\\ken-dev-bi002\DVPKicker\users.xml" -ContentType 'application/json' -Headers $headers

