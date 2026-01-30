\# Exception Id
## Format


custom exception is formatted as


```

\[<mycustom-exception-id>]\[<mycustom-exception-id-name>]<exception-message>

```



where 



`<mycustom-exception-id>` is formatted as



```
<mycustom-exception-from-shorthand>-<mycustom-exception-type-id>-<mycustom-exception-id>

```


which



`<mycustom-exception-type-id>` : indicates the type of received exception. Formatted as`<mycustom-exception-major-type-id>.<mycustom-exception-minor-type-id>.<mycustom-exception-patch-type-id>`  



Its format is based on the standard naming convention of the version id (`<major-version-id>`.`<minor-version-id>`.`<patch-version-id>`) (such as `4.7.2` in context of `.NET Framework 4.7.2`)



and 



`<mycustom-exception-id>` consists of three digits that corresponds to `<mycustom-exception-type-id>`



> \[!IMPORTANT]
>  the exception type id `<mycustom-exception-type-id>` just corresponds to `<mycustom-exception-id-name>` which indicates the main reason of exception.
>

> Even`<mycustom-exception-type-id>`are same for  two different `<mycustom-exception-minor-type-id>`,
>
> they might have a slightly different type of `exception` in context of `<mycustom-exception-minor-type-id><mycustom-exception-patch-type-id>`.

> 
> And also applied for `<mycustom-exception-id-name>` 

>
> For example,

>
> Take `UT-1.1.1-100` and `UT-1.2.1-100` for examples.
>
> the  `<mycustom-exception-id>` 100 in the first exception  (`UT-1.1.1-100`) 
>
> might indicates the received exception is slightly different than  received exception that matches to the second exception (`UT-1.2.1-100`),
>
> even if  `<mycustom-exception-id>` in the first exception  (`UT-1.1.1-100`) and second exception (`UT-1.2.1-100`) are BOTH 100,
> 
> as `<mycustom-exception-minor-type-id>` in the first exception  (`UT-1.1.1-100`) and second exception (`UT-1.2.1-100`) are NOT same.

