## SASS
- A superset of css
- we still have styling blocks
```scss
head {
   color: blue
}
```
## React Testing
### Snapshot Testing
- using a library to pre-render our react code, then compare that info with a test renderer.
- Testing the state of your components

## React Deployment
- use travis for linting and testing
- S3 Deployment
1. Create S3 Bucket
2. Disable Permission Blocking
3. This should be prompted on bucket creation
4. Go to Properties, and enable static website hosting
5. Upload Files
6. Click next until you see section about permissions
7. Make sure permissions are unlocked
8. Deploy