NAME  | TYPE | COMMENT
--- | --- | ---
timeSpanFromSeconds | Int | Defines the number of seconds between every check
services | Array<Service> | List of services to be checked at every cycle
services/serviceName | String | Name of the service to be checked at every cycle
services/maxRetryCount | Int | Number of service restart to be attempted before sending a notification
services/failMessage | String | Body of the notification to be sent when Elfo.Wardein is not able to restart the service after a specified number of attempts
services/restoredMessage | String | Body of the message to be sent when the service is restarted succesfully by Elfo.Wardein
services/recipientAddress | String | WebHook url or mail of the recipients (separated by ‘;’ in case of multiple recipients
services/notificationType | String | Type of notification to be sent. Currently Elfo.Wardein supports:<br>-	Mail<br>-	Teams
persistenceType | String | Where to store Elfo.Wardein data/status. Currently Elfo.Wardein supports:<br>-	JSON
maintenanceModeStatus | Element | Maintenance mode status. This setting is managed by Elfo.Wardein and must not be modified by the user
maintenanceModeStatus/durationInSeconds | Int | Maintenance mode timeout. This setting is managed by Elfo.Wardein and must not be modified by the user
maintenanceModeStatus/isInMaintenanceMode | Bool | True if maintenance mode is enabled. This setting is managed by Elfo.Wardein and must not be modified by the user
maintenanceModeStatus/ maintenanceModeStartDateInUTC | DateTime | Maintenance mode starting date. This setting is managed by Elfo.Wardein and must not be modified by the user