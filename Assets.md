I should have a function that recognizes assets, like `asset()`.
Then, I can add hashing to the filename in Webpack and this function would append the correct hash to the asset.

This would solve the issue of live development (I think).
Webpack should create a manifest that maps between the unhashed and hashed filename.
Sphinx should read this manifest and use the hashed filenames.