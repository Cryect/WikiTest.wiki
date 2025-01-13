```mermaid
flowchart TD
Start --> AreWeLoggedIn{Are We Logged In}
subgraph Lobby
 AreWeLoggedIn -- Yes --> LoggedInOnlineCheck{Are We Online}
 AreWeLoggedIn -- No --> LoggedOutOnlineCheck{Are We Online}
 LoggedInOnlineCheck -- Yes --> UpdateBuildInfo[Update Build Info]
 LoggedInOnlineCheck -- No --> ShowBuilds{Show Techniques}
 UpdateBuildInfo --> ShowBuilds
 LoggedOutOnlineCheck -- Yes --> AskToLogin[Ask To Login]
 AskToLogin -- Logged In --> UpdateBuildInfo
end

ShowBuilds -- Addressable Technique Selected --> IsAddressableTechniqueDownloaded
ShowBuilds -- APK Technique Selected --> IsTechniqueInstalled

subgraph AddressableTechnique[Addressable Technique]
 IsAddressableTechniqueDownloaded{Is Downloaded}
 IsAddressableTechniqueDownloaded -- Yes --> StartAddressableTechnique[Start Technique]
 IsAddressableTechniqueDownloaded -- No --> CheckOnlineForTechnique{Are We Online}
 CheckOnlineForTechnique -- Yes --> DownloadTechnique[Download Technique]
 DownloadTechnique --> StartAddressableTechnique
end

subgraph ApkTechnique[APK Technique]
 IsTechniqueInstalled{Is Installed}
 IsTechniqueInstalled -- Yes --> StartApkTechnique[Start Technique]
 IsTechniqueInstalled -- No --> InformUserToInstall[Inform User Needs Technique Installed]
end
```