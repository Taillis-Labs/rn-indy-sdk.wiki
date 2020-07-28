```
import identity from './identity';

const pool = await identity.pool.create();
passCode = cuid();
const config = { id: `wallet-${passCode}` };
const credentials = { key: passCode };
await identity.wallet.create({
  config,
  credentials,
});
const wallet = await identity.wallet.open({
  config,
  credentials,
});

const [did] = await identity.did.createAndStore({
  wallet,
  info: { seed: '000000000000000000000000Steward2' },
});

const {
  data: { schemaId, credDefId },
} = await axios.get(`${GOV_URL}/government/ids`);
const schema = await identity.getSchemaFromLedger({
  pool,
  did,
  schemaId,
});

const credDef = await identity.getCredDefFromLedger({
  pool,
  did,
  credDefId,
});

const masterSecretId = await identity.prover.createMasterSecret({
  wallet,
});

const { data: offer } = await axios.get(`${GOV_URL}/government/offer`);
const [credReq, credReqMetadata] = await identity.prover.createCredentialReq({
  wallet,
  did,
  offer,
  credDef,
  masterSecretId,
});

const { data: creds } = await axios.post(`${GOV_URL}/government/credentials`, {
  credReq,
  offer,
});

await identity.prover.storeCredential({
  wallet,
  credReqMetadata,
  creds,
  credDef,
});
```