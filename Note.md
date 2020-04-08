## Material icons

As I installed and used material icons following instructions in the [official doc](https://material-ui.com/components/icons/#material-icons), everyting was OK in development but it would not get compiled for some reason.
So as a workaround, I made custom material icon components using Material-UI's [`SvgIcon`](https://material-ui.com/components/icons/#svgicon) component.
I manually copied each icon's SVG path from the [mui-org/material-ui](https://github.com/mui-org/material-ui/blob/master/packages/material-ui-icons/src/Search.js) repo.

## Spacer for the `Toolbar` at the top of the page

- The easiest approach is to use another `Toolbar` instance as a spacer.

```jsx
<>
  <AppBar className={classNames.appBar}>
    <Toolbar className={classNames.toolbar}>
      <IconButton>
        <AppLink to="/" className={classNames.appLink}>
          <HomeIcon />
        </AppLink>
      </IconButton>
      <IconButton>
        <AppLink to="/blog" className={classNames.appLink}>
          <NoteIcon />
        </AppLink>
      </IconButton>
    </Toolbar>
  </AppBar>

  {/* A spacer that takes the navber height */}
  <Toolbar />
</>
```