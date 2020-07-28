```
const gouvernment = {};
var {
  log,
  logGouvernment,
  logOK,
  sendToPharmacist,
  logKO,
  createAndOpenWallet,
  closeAndDeleteWallet,
  createAndOpenPoolHandle,
  closeAndDeletePoolHandle,
  createAndStoreMyDid,
  postSchemaToLedger,
  getSchemaFromLedger,
  postCredDefToLedger,
  sleep
} = require("./wallet-ledger-misc");
const indy = require("indy-sdk");
const express = require("express");
const bodyParser = require("body-parser");
const app = express();
var readline = require("readline-sync");
const util = require("./util");

app.use(bodyParser.urlencoded({ extended: true }));

//Main code starts here
async function run() {
  log("Set protocol version 2");
  await indy.setProtocolVersion(2);

  log("Gouvernment Open connections to ledger");
  gouvernment.poolHandle = await createAndOpenPoolHandle("gouvernment");

  log("Gouvernment Creates Wallet");
  gouvernment.wallet = await createAndOpenWallet("gouvernment");

  log("Gouvernment Create DID");
  gouvernment.did = await createAndStoreMyDid(
    gouvernment.wallet,
    "000000000000000000000000Steward1"
  );
  logKO("\tGouvernment's DID is: " + gouvernment.did);

  logGouvernment("Gouvernment creates credential schema");
  {
    const [schemaId, schema] = await indy.issuerCreateSchema(
      gouvernment.did,
      "gvt",
      "1.0",
      `["name", "age", "sex", "height"]`
    );
    gouvernment.schemaId = schemaId;
    gouvernment.schema = schema;
  }

  logGouvernment("Gouvernment posts schema to ledger");
  await postSchemaToLedger(
    gouvernment.poolHandle,
    gouvernment.wallet,
    gouvernment.did,
    gouvernment.schema
  );

  logGouvernment("Gouvernment gets schema from ledger");
  gouvernment.schema = await getSchemaFromLedger(
    gouvernment.poolHandle,
    gouvernment.did,
    gouvernment.schemaId
  );

  logGouvernment("Gouvernment creates credential definition for schema");
  {
    const [
      credDefId,
      credDef
    ] = await indy.issuerCreateAndStoreCredentialDef(
      gouvernment.wallet,
      gouvernment.did,
      gouvernment.schema,
      "tag1",
      "CL",
      { support_revocation: false }
    ); //This example doesn't cover revocation case
    gouvernment.credDefId = credDefId;
    gouvernment.credDef = credDef;
  }

  logGouvernment("Gouvernment posts credential definition");
  await postCredDefToLedger(
    gouvernment.poolHandle,
    gouvernment.wallet,
    gouvernment.did,
    gouvernment.credDef
  );

  log(
    "Gouvernment shares public data (schema ID, credential definition ID, ...) (via HTTP or other communication protocol) ..."
  );

  //Sending SchemaId to Pharmacist
  logKO("\tSchemaId: " + gouvernment.schemaId);
  await sendToPharmacist("schemaId", gouvernment.schemaId);

  //Sending CredDefId to Pharmacist
  logKO("\tCredential Defination ID: " + gouvernment.credDefId);
  await sendToPharmacist("credDefId", gouvernment.credDefId);

  logGouvernment("Gouvernment creates credential offer");
  gouvernment.credOffer = await indy.issuerCreateCredentialOffer(
    gouvernment.wallet,
    gouvernment.credDefId
  );

  log(
    "Transfer credential offer from 'Gouvernment' to 'Pharmacist' (via HTTP or other) ..."
  );
  await sendToPharmacist("credOffer", JSON.stringify(gouvernment.credOffer));

  logOK("\nWaiting for Credential Request from pharmacist!");
  while (gouvernment.credReq == undefined) {
    await sleep(2000);
  }

  const tailsWriterConfig = {
    base_dir: util.getPathToIndyClientHome() + "/tails",
    uri_pattern: ""
  };
  const tailsWriter = await indy.openBlobStorageWriter(
    "default",
    tailsWriterConfig
  );
  logGouvernment("Gouvernment creates credential");
  {
    const credValues = {
      sex: {
        raw: "male",
        encoded: "5944657099558967239210949258394887428692050081607692519917050"
      },
      name: { raw: "Alex", encoded: "1139481716457488690172217916278103335" },
      height: { raw: "175", encoded: "175" },
      age: { raw: "28", encoded: "28" }
    };
    const [cred, _i, _d] = await indy.issuerCreateCredential(
      gouvernment.wallet,
      gouvernment.credOffer,
      gouvernment.credReq,
      credValues,
      undefined,
      tailsWriter
    );
    gouvernment.cred = cred;
  }

  logGouvernment(
    "Transfer credential from 'Gouvernment' to 'Pharmacist' (via HTTP or other) ..."
  );
  await sendToPharmacist("cred", JSON.stringify(gouvernment.cred));
  gouvernment.cred = undefined;

  readline.question(
    "\n\nCredential successfully issued from gouvernment to pharmacist, Press enter to terminate this session, delete gouvernment wallet, pool handle and teriminate program:"
  );

  log("Gouvernment close and delete wallets");
  await closeAndDeleteWallet(gouvernment.wallet, "gouvernment");

  log("Gouvernment close and delete poolHandles");
  await closeAndDeletePoolHandle(gouvernment.poolHandle, "gouvernment");
}

app.post("/gouvernment", (req, res) => {
  let type = req.body.type;
  let message = req.body.message;
  switch (type) {
    case "credReq":
      gouvernment.credReq = JSON.parse(message);
      break;
    default:
      break;
  }
  res.status(200).send({ status: 200 });
});

app.listen(3000, () => {
  console.log("Gouvernment started on port 3000!");
  run();
});
```