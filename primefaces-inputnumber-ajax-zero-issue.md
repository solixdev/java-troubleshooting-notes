# PrimeFaces InputNumber: Ajax ValueChange Event Not Triggered When Entering Zero

## Overview

While working on a JSF application using PrimeFaces, I encountered an
unexpected behavior with the `p:inputNumber` component.

When the input field was initially empty and the user entered `0`, the
Ajax event was not triggered. However, entering a non-zero number
triggered the Ajax request as expected.

This document describes the problem, the troubleshooting steps, the
approaches I tested, and the workaround that eventually solved it.

**The important part:** I was able to resolve this issue without
modifying, upgrading, or downgrading the PrimeFaces library.

## Environment

-   PrimeFaces version: **13.0.10**
-   Java EE / JSF application
-   Component: `p:inputNumber`
-   Context: PrimeFaces `p:dataTable`
-   JavaScript Ajax behavior: `p:ajax`

## Problem Description

The issue occurred when adding a new row to a PrimeFaces DataTable
containing a `p:inputNumber` component.

The input field was initially empty because the newly created DTO had a
`null` value.

The following behavior was observed:

1.  Create a new row in the DataTable.
2.  The `p:inputNumber` field is initially empty.
3.  Enter `0` and leave the input field.
4.  The Ajax request is not triggered, and the server-side listener is
    not executed.
5.  Enter a non-zero number, for example `2026`.
6.  The Ajax request is triggered successfully.
7.  Enter `0` again.
8.  This time, the Ajax request is triggered successfully.

In other words, the problem occurred specifically when changing the
initial empty value to zero.

## Initial Implementation

The initial implementation used `p:ajax` with the `valueChange` event:

``` xml
<p:inputNumber
    id="something"
    value="#{bean.aDecimalField}"
    minValue="0"
    maxValue="9999"
    decimalSeparator=""
    thousandSeparator="">

    <p:ajax
        event="valueChange"
        process="@this"
        partialSubmit="true"
        listener="#{bean.anAjaxListenerMethod(variable)}" />

</p:inputNumber>
```

The server-side listener was responsible for validating the entered
year.

## Troubleshooting and Approaches Tested

Several approaches were tested to identify the source of the problem.

### 1. Changing the Ajax Event from `valueChange` to `change`

First, I replaced:

``` xml
<p:ajax event="valueChange" ... />
```

with:

``` xml
<p:ajax event="change" ... />
```

However, the behavior remained exactly the same. Entering zero into an
initially empty field still did not trigger the Ajax request.

### 2. Using `immediate="true"`

I also tested the `immediate` attribute to see whether changing the JSF
lifecycle phase would make a difference.

It did not solve the problem.

### 3. Using `valueChangeListener`

The `valueChangeListener` attribute was also considered and tested.

However, it did not solve the issue because the problem was occurring
before the server-side listener could be invoked.

A server-side value change listener cannot execute if the browser does
not send the corresponding request.

### 4. Checking the Runtime PrimeFaces Version

To make sure the application was actually using the expected PrimeFaces
version, I checked the runtime library.

The result confirmed that the application was running with:

``` text
PrimeFaces 13.0.10
```

The Maven dependency tree was also checked to rule out an unexpected
PrimeFaces dependency version.

### 5. Testing with JavaScript Console Logs

To determine whether the Ajax request was being triggered at all, I
temporarily removed the server-side listener and added JavaScript
callbacks:

``` xml
<p:inputNumber
    id="something"
    value="#{bean.aDecimalField}">

    <p:ajax
        event="change"
        process="@this"
        onstart="console.log('AJAX STARTED')"
        oncomplete="console.log('AJAX COMPLETED')"
        onerror="console.log('AJAX ERROR')" />

</p:inputNumber>
```

The browser console confirmed that:

-   Entering `0` into an initially empty field did not trigger the Ajax
    request.
-   Entering a non-zero number triggered the Ajax request.
-   After entering a non-zero number, entering `0` also triggered the
    Ajax request.

This confirmed that the problem was not simply related to the Java
listener or its implementation.

### 6. Replacing `p:inputNumber` with `p:inputText`

As another test, I temporarily replaced `p:inputNumber` with
`p:inputText`:

``` xml
<p:inputText
    id="something"
    value="#{bean.aDecimalField}">

    <p:ajax
        event="change"
        process="@this"
        listener="#{bean.anAjaxListenerMethod(variable)}" />

</p:inputText>
```

With `p:inputText`, entering zero into the initially empty field
triggered the Ajax request correctly.

This helped narrow down the problem to the behavior of `p:inputNumber`,
rather than the backing bean, DTO binding, or general JSF Ajax
processing.

## Final Solution: Using the `blur` Event

After testing the approaches above, I replaced the Ajax event with
`blur`.

The following implementation solved the problem in my environment:

``` xml
<p:inputNumber
    id="something"
    value="#{bean.aDecimalField}"
    minValue="0"
    maxValue="9999"
    decimalSeparator=""
    thousandSeparator="">

    <p:ajax
        event="blur"
        process="@this"
        partialSubmit="true"
        listener="#{bean.anAjaxListenerMethod(variable)}" />

</p:inputNumber>
```

### Why did this work?

Unlike relying on the `change` event, the `blur` event is triggered when
the input field loses focus.

This allowed the Ajax request to be sent when the user entered zero into
the initially empty field and then moved away from it.

**Result:** The server-side listener was executed correctly, including
when the initial value was empty and the entered value was `0`.

## Alternative Solution

If you do not specifically need the numeric formatting and features
provided by `p:inputNumber`, replacing it with `p:inputText` may also
solve the problem.

For example:

``` xml
<p:inputText value="#{bean.aDecimalField}">
    <p:ajax
        event="change"
        process="@this"
        listener="#{bean.anAjaxListenerMethod(variable)}" />
</p:inputText>
```

However, if you want to keep `p:inputNumber` and its numeric features,
using:

``` xml
<p:ajax event="blur" ... />
```

is a practical alternative.

## Version Compatibility

The workaround described in this document was tested in **PrimeFaces
13.0.10 only**.

I did not test this issue or the proposed workaround in older PrimeFaces
versions.

However, according to the official PrimeFaces documentation, `blur` is
listed as a supported Ajax behavior event for `p:inputNumber` in older
documentation as well.

For example:

-   [PrimeFaces 7 - InputNumber
    Documentation](https://github.com/primefaces/primefaces/blob/master/docs/7_0/components/inputnumber.md)
-   [PrimeFaces 11 - InputNumber
    Documentation](https://github.com/primefaces/primefaces/blob/master/docs/11_0_0/components/inputnumber.md)

Based on this documentation, it is reasonable to expect that the `blur`
approach may also work in older PrimeFaces versions.

**Important:** This is based on documented event support, not on
practical testing. Compatibility with older versions has not been
independently verified.

If you encounter the same behavior in an older version, you can try the
`blur` approach and verify it in your own environment.

## Related Issue in the Official PrimeFaces Repository

This behavior had already been reported in the official PrimeFaces
repository.

The following issue describes a very similar problem:

[PrimeFaces Issue #9531 - InputNumber: Ajax-Change-Event not
triggered](https://github.com/primefaces/primefaces/issues/9531)

The issue describes the same general scenario:

-   The input field is initially empty.
-   The user enters `0`.
-   The Ajax change event is not triggered.
-   Entering a non-zero number works as expected.

A workaround was also discussed in that issue.

This confirms that the behavior was previously reported by other
developers. The purpose of this document is not to claim discovery of a
new PrimeFaces bug, but to share another practical troubleshooting
experience and a workaround tested with PrimeFaces 13.0.10.

## Important Note: Server-Side Validation

Even when using Ajax for immediate validation, server-side validation
should also be performed when saving the form.

Ajax behavior should not be the only mechanism responsible for ensuring
data integrity.

For example, if the entered year must be greater than zero and cannot
exceed the current year, these rules should also be checked during the
final save operation.

## Conclusion

The issue was resolved without modifying or changing the PrimeFaces
library version.

The main findings were:

-   Changing `valueChange` to `change` did not solve the problem.
-   Using `immediate="true"` did not solve the problem.
-   Using `valueChangeListener` did not solve the problem.
-   Replacing `p:inputNumber` with `p:inputText` worked.
-   Keeping `p:inputNumber` and changing the Ajax event to `blur` also
    worked.

If you encounter a similar issue with `p:inputNumber`, try the `blur`
event before considering changes to the PrimeFaces library or replacing
the component.

------------------------------------------------------------------------

**Tested with:** PrimeFaces 13.0.10

**Related issue:** [PrimeFaces
#9531](https://github.com/primefaces/primefaces/issues/9531)
