
 This command returns the Repository information linked with the Wiki using restAPI.

```PowerShell
<#
.Synopsis
   Lists Wikis and the repositories related.
.DESCRIPTION
   This command returns the Repository information linked with the Wiki using restAPI.
.EXAMPLE
   
   Get-AzureDevopsWikiInfo -Organization 'CSUDocs' -Project 'Azure-Arc' -Verbose

   VERBOSE: GET https://dev.azure.com/CSUDocs/Azure-Arc/_apis/wiki/wikis?api-version=6.1-preview.2 with 0-byte payload
   VERBOSE: received -1-byte response of content type application/json; charset=utf-8; api-version=6.1-preview.2
   VERBOSE: GET https://dev.azure.com/CSUDocs/Azure-Arc/_apis/git/repositories/87575f66-e765-4080-a470-962f4e132069 with 0-byte payload
   VERBOSE: received 1893-byte response of content type application/json; charset=utf-8; api-version=6.0

   WikiID         : cd9fff41-b75b-4ee7-9fd2-0c5b0fbe6773
   WikiName       : Azure Arc
   WikiType       : codeWiki
   RepositoryID   : 87575f66-e765-4080-a470-962f4e132069
   RepositoryName : Azure-Arc

   This command returns the Repository information linked with the Wiki.
#>

Function Get-AzureDevopsWikiInfo { 
[Cmdletbinding()]
Param(

[Parameter(Mandatory = $true)]
$Organization,
[Parameter(Mandatory = $true)]
$Project,
$ApiVersion='6.1-preview.2',
$PatToken = 'cg35emvocfl2ycbz4oslslgewfw6bxtrrigj3ork3xtvwwj3dygq'

)


$Header = @{Authorization = 'Basic ' + [Convert]::ToBase64String([Text.Encoding]::ASCII.GetBytes(":$($PatToken)")) }

$WikiURL = "https://dev.azure.com/$Organization/$Project/_apis/wiki/wikis?api-version=$ApiVersion"


Invoke-RestMethod -Method Get -Uri $WikiURL -Headers $Header | ForEach-Object {


$RepoURL = "https://dev.azure.com/$Organization/$Project/_apis/git/repositories/$($_.Value.repositoryId)"


[PsCustomObject]@{

WikiID = $_.Value.id
WikiName = $_.Value.name
WikiType = $_.Value.type
RepositoryID = $_.Value.repositoryId
RepositoryName = (Invoke-RestMethod -Method Get -Uri $RepoURL -Headers $Header).name

}

}

}

Get-AzureDevopsWikiInfo -Organization 'CSUDocs' -Project 'Azure-Arc' -Verbose
```