## Resolve Extensions

Although it's such a minor thing, I try to avoid putting .jsx at the end of every "import" line as this can be completed by webpack. To do this add 

```javascript     
        resolve: {
            extensions: ['.jsx', '.js', '.css', '.scss', '.jpeg', '.jpg', '.png', '.gif']
        },
```

to the config object in webpack. I also went through and removed the .jsx extensions from the import lines. The commit was [4f2e9d4bb931de876a3bf4ea2112b652d817051c](https://github.com/Xmerr/Example/commit/4f2e9d4bb931de876a3bf4ea2112b652d817051c)
