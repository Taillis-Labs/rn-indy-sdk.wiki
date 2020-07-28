```
const government = {};
var {
  log,
  logGovernment,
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

  log("Government Open connections to ledger");
  government.poolHandle = await createAndOpenPoolHandle("government");

  log("Government Creates Wallet");
  government.wallet = await createAndOpenWallet("government");

  log("Government Create DID");
  government.did = await createAndStoreMyDid(
    government.wallet,
    "000000000000000000000000Steward1"
  );
  logKO("\tGovernment's DID is: " + government.did);

  logGovernment("Government creates credential schema");
  {
    const [schemaId, schema] = await indy.issuerCreateSchema(
      government.did,
      "gvt",
      "1.0",
      `["name", "age", "sex", "height"]`
    );
    government.schemaId = schemaId;
    government.schema = schema;
  }

  logGovernment("Government posts schema to ledger");
  await postSchemaToLedger(
    government.poolHandle,
    government.wallet,
    government.did,
    government.schema
  );

  logGovernment("Government gets schema from ledger");
  government.schema = await getSchemaFromLedger(
    government.poolHandle,
    government.did,
    government.schemaId
  );

  logGovernment("Government creates credential definition for schema");
  {
    const [
      credDefId,
      credDef
    ] = await indy.issuerCreateAndStoreCredentialDef(
      government.wallet,
      government.did,
      government.schema,
      "tag1",
      "CL",
      { support_revocation: false }
    ); //This example doesn't cover revocation case
    government.credDefId = credDefId;
    government.credDef = credDef;
  }

  logGovernment("Government posts credential definition");
  await postCredDefToLedger(
    government.poolHandle,
    government.wallet,
    government.did,
    government.credDef
  );

  log(
    "Government shares public data (schema ID, credential definition ID, ...) (via HTTP or other communication protocol) ..."
  );

  //Sending SchemaId to Pharmacist
  logKO("\tSchemaId: " + government.schemaId);
  await sendToPharmacist("schemaId", government.schemaId);

  //Sending CredDefId to Pharmacist
  logKO("\tCredential Defination ID: " + government.credDefId);
  await sendToPharmacist("credDefId", government.credDefId);

  logGovernment("Government creates credential offer");
  government.credOffer = await indy.issuerCreateCredentialOffer(
    government.wallet,
    government.credDefId
  );

  log(
    "Transfer credential offer from 'Government' to 'Pharmacist' (via HTTP or other) ..."
  );
  await sendToPharmacist("credOffer", JSON.stringify(government.credOffer));

  logOK("\nWaiting for Credential Request from pharmacist!");
  while (government.credReq == undefined) {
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
  logGovernment("Government creates credential");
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
      government.wallet,
      government.credOffer,
      government.credReq,
      credValues,
      undefined,
      tailsWriter
    );
    government.cred = cred;
  }

  logGovernment(
    "Transfer credential from 'Government' to 'Pharmacist' (via HTTP or other) ..."
  );
  await sendToPharmacist("cred", JSON.stringify(government.cred));
  government.cred = undefined;

  readline.question(
    "\n\nCredential successfully issued from government to pharmacist, Press enter to terminate this session, delete government wallet, pool handle and teriminate program:"
  );

  log("Government close and delete wallets");
  await closeAndDeleteWallet(government.wallet, "government");

  log("Government close and delete poolHandles");
  await closeAndDeletePoolHandle(government.poolHandle, "government");
}

app.post("/government", (req, res) => {
  let type = req.body.type;
  let message = req.body.message;
  switch (type) {
    case "credReq":
      government.credReq = JSON.parse(message);
      break;
    default:
      break;
  }
  res.status(200).send({ status: 200 });
});

app.listen(3000, () => {
  console.log("Government started on port 3000!");
  run();
});

```