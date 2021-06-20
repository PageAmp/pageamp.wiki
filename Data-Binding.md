Data binding support in PageAmp build on reactive [expressions](Reactive-Logic#logic-expressions) and [scopes](Reactive-Logic#logic-scopes).

## Data Context

Elements in a page can be given a *data context* using the reserved `:data` attribute. For example this code:

```html
<div :data=[[{"name":"Joe", "role":"Admin"}]]>
  <div>Name: [[data.name]]</div>
  <div>Role: [[data.role]]</div>
</div>
```

generates this output:

```html
<div>
  <div>Name: Joe</div>
  <div>Role: Admin</div>
</div>
```

So far, nothing new compared to normal PageAmp behaviour: it could actually be implemented using any other name for the `:data` attribute.

TBD: data context cascading, refinement/replacement

## Data Attribute

What makes `:data` special, is:

1. if it "points" to `null`, the element is automatically hidden
2. if it "points" to an *array*, the element is automatically replicated.

For example this:

```html
<div :data=[[null]]>
  <div>Name: [[data.name]]</div>
  <div>Role: [[data.role]]</div>
</div>
```

generates:

```html
<div style="display: none">
  <div>Name: </div>
  <div>Role: </div>
</div>
```

## Replication

If `:data` "points" to an *array*, the element is automatically replicated. For example this code:

```html
<div :data=[[ [
    {"name":"Ann", "role":"Admin"},
    {"name":"Joe", "role":"Account"}
] ]]>
  <div>Name: [[data.name]]</div>
  <div>Role: [[data.role]]</div>
</div>
```

generates this output:

```html
<div>
  <div>Name: Ann</div>
  <div>Role: Admin</div>
</div><div>
  <div>Name: Joe</div>
  <div>Role: Account</div>
</div>
```

When `:data` value change, replication is updated: array lenght increases some new clones are added, if it decreases dome old clones are removes, and if it stays the same all old clones are retained. In any case, of course, the contents of the remaining clones are updated.

Elements with a `:data` attribute can declare handlers for added and removed clones with `:on-add-clone` and `:on-remove-clone`. This can be used to implement visual animation for clone addition and removal.

TBD: `:on-add-clone`, `:on-remove-clone` examples

