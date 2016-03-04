## Tutorial: Creating and Configuring a Service

To create a service is simple, just type: _service -create [Service Name]_

Output:<br/>
`#> service -create Example` <br/>
`New service added`

Now select the service that will we configure, typing: _service -select [Service Name]_

Output:<br/>
`#> service -select Example`<br/>
`Service selected`

To configure a property, use: `service -setprop Property=Value`

Output:<br/>
`#> service -setprop RepeatEvery=20`<br/>
`Property setted`

To view configured property, use: `service -view`

Output: <br/>
`#> service -view`<br/>

`Name: Example`<br/>
`Description: null`<br/>
`Ref URL: null`<br/>
`Repeat Every: 20 Seconds`<br/>
`Watcher: null`<br/>
`Extended Properties: `

The property "description" supports spacing, however it is necessary to inform the ASC character using the ESCAPE notation \0:<br/>
`#> service -setprop Description=My\0Simple\0Example`<br/>
`Property setted`

<br/>
Output:<br/>
`#> service -view`<br/>
`Name: Example`<br/>
`Description: My Simple Example`<br/>
`Ref URL: null`<br/>
`Repeat Every: 20 Seconds`<br/>
`Watcher: null`<br/>
`Extended Properties: `


Use _service -help_ for more commands.