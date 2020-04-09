Using the [better-sqlite3](https://github.com/JoshuaWise/better-sqlite3) wrapper

Here are the steps to use it:

1. Install AergoLite on your computer

2. Build the amalgamation

```
make amalgamation
```

3. Install better-sqlite3 using the AergoLite amalgamation

```
npm install better-sqlite3 --build-from-source --sqlite3=/path/to/aergolite/amalgamation/
```

4. Comment line 15 of `node_modules/better-sqlite3/lib/database.js`:

```
  //if (filename.toLowerCase().startsWith('file:')) throw new TypeError('URI filenames are reserved for internal use only');
```

5. Patch the executable:

> *Note:* another option would be to update the gyp file to include the dependencies on the binary at build time.

#### On Linux

Clone, compile and install [patchelf](https://github.com/NixOS/patchelf)

Then run:

```
cd node_modules/better-sqlite3/build/Release/
patchelf  --add-needed  libbinn.so  better_sqlite3.node
patchelf  --add-needed  libsecp256k1-vrf.so  better_sqlite3.node
patchelf  --set-rpath  /usr/local/lib/  better_sqlite3.node
cd -
```

Verify using:

```
ldd node_modules/better-sqlite3/build/Release/better_sqlite3.node
```

#### On Mac

Clone and compile the [insert_dylib](https://github.com/Tyilo/insert_dylib)

Patch using these commands:

```
cd node_modules/better-sqlite3/build/Release/
path/to/insert_dylib  --inplace  /usr/local/lib/libbinn.dylib  better_sqlite3.node
path/to/insert_dylib  --inplace  /usr/local/lib/libsecp256k1-vrf.dylib  better_sqlite3.node
cd -
```

Verify using:

```
otool -L node_modules/better-sqlite3/build/Release/better_sqlite3.node
```


## Using

Here is a sample script:

```node.js
const options = { verbose: console.log };
const uri = 'file:test.db?blockchain=on&discovery=local:4329';
const db = require('better-sqlite3')(uri, options);

res = db.prepare('PRAGMA blockchain_status').get();
console.log(res);

const timer = setInterval(function(){
  res = db.prepare('PRAGMA nodes').get();
  console.log(res);
  if (res.external != 'yes') {
    clearInterval(timer);
    onDbReady();
  }
}, 1000);

function onDbReady() {

  console.log('OK. this node is part of the blockchain network');

  setTimeout(function(){
    console.log('closing...');
    db.close();
  }, 2000);

}
```

Signing a transaction from the blockchain admin:

```node.js
db.function('sign_transaction', function(data){
  console.log("txn to be signed:", data)
  var signature = sign(data, privkey)
  return pubkey.toString('hex') + ':' + signature.toString('hex')
});
```

Receiving a notification of a processed transaction:

```node.js
db.function('transaction_notification', function(nonce, status){
  console.log("transaction " + nonce.toString() + ": " + status)
  return null
});
```

Receiving notification of local db update:

```node.js
db.function('update_notification', function(unused){
  console.log("update received")
  return null
});
```