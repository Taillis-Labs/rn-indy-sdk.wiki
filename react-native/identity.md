```
import cuid from 'cuid';
import { writeFile } from 'react-native-fs';
import indy from 'rn-indy-sdk';
import { INDY } from '../../../utils/constants';
import { poolGenesisTxnData } from './helpers';

global.Buffer = global.Buffer || require('buffer').Buffer;

const bufferFrom = require('buffer-from');
/** Indy Pool */
const generateGenesisFile = async filePath =>
  writeFile(filePath, poolGenesisTxnData());

export const pool = {
  create: async () => {
    const POOL_NAME = cuid();
    const poolGenesisTxnPath = `/storage/emulated/0/Android/data/com.app/files/${POOL_NAME}.txn`;
    await generateGenesisFile(poolGenesisTxnPath);

    const poolConfig = {
      [INDY.GENESIS_TXN]: poolGenesisTxnPath,
    };

    await indy.createPoolLedgerConfig(POOL_NAME, JSON.stringify(poolConfig));
    await indy.setProtocolVersion(2);
    const pool = await indy.openPoolLedger(
      POOL_NAME,
      JSON.stringify(poolConfig),
    );
    return pool;
  },
};

/** Indy Wallet */
export const wallet = {
  create: async ({ config, credentials }) =>
    indy.createWallet(config, credentials),
  open: async ({ config, credentials }) => indy.openWallet(config, credentials),
  close: async ({ info, wallet }) => indy.createAndStoreMyDid(wallet, info),
  delete: async ({ config, credentials }) =>
    indy.deleteWallet(config, credentials),
};

/** Indy DID */
export const did = {
  createAndStore: async ({ info, wallet }) =>
    indy.createAndStoreMyDid(wallet, info),
  keyForDid: async ({ pool, wallet, did }) =>
    indy.keyForDid(pool, wallet, did),
};

/** Indy Crypt and Decrypt */
export const cryptoAnon = {
  crypt: async ({ recipientVk, did, verkey, nonce }) => {
    const connectionResponse = JSON.stringify({ did, verkey, nonce });
    return indy.cryptoAnonCrypt(
      recipientVk,
      bufferFrom(connectionResponse, 'utf8'),
    );
  },
  authDecrypt: async ({ wallet, recipientVk, encryptedMsgRaw }) =>
    indy.cryptoAuthDecrypt(wallet, recipientVk, encryptedMsgRaw),
  authCrypt: async ({ wallet, senderVk, recipientVk, messageRaw }) =>
    indy.cryptoAuthCrypt(wallet, senderVk, recipientVk, bufferFrom(messageRaw)),
};
/** Indy Prover */
/** Indy Prover */
export const prover = {
  createMasterSecret: async ({ wallet, masterSecretId }) =>
    indy.proverCreateMasterSecret(wallet, masterSecretId),
  createCredentialReq: async ({
    wallet,
    did,
    offer,
    credDef,
    masterSecretId
  }) =>
    indy.proverCreateCredentialReq(wallet, did, offer, credDef, masterSecretId),
  storeCredential: async ({
    wallet,
    credId,
    credReqMetadata,
    creds,
    credDef,
    revRegDef
  }) =>
    indy.proverStoreCredential(
      wallet,
      credId,
      credReqMetadata,
      creds,
      credDef,
      revRegDef
    ),
  proverGetCredentialsForProofReq: ({ wallet, proofReq }) =>
    indy.proverGetCredentialsForProofReq(wallet, proofReq),
  searchCredentials: async ({ wallet, type, query, options }) => {
    return indy.openWalletSearch(wallet, type, query, options);
  },
  fetch: async ({ wallet, search, count }) => {
    return indy.fetchWalletSearchNextRecords(wallet, search, count);
  },
  getCredentials: async ({ wallet, filter }) => {
    return indy.proverGetCredentials(wallet, filter)
  },
  getCredential: async ({ wallet, credId }) => {
    return indy.proverGetCredential(wallet, credId)
  },
  proverCreateProof: async ({
    wallet,
    proofReq,
    requestedCredentials,
    masterSecretId,
    schemas,
    credDefs,
    revocStates
  }) => {
    return indy.proverCreateProof(
      wallet,
      proofReq,
      requestedCredentials,
      masterSecretId,
      schemas,
      credDefs,
      revocStates
    )
  }
};

export const verifier = {
  verifieProof: async () => { },
};

export const getCredDef = async ({ pool, did, id }) => {
  const getCredDefRequest = await indy.buildGetCredDefRequest(did, id);
  const getCredDefResponse = await indy.submitRequest(
    pool,
    getCredDefRequest,
  );
  return indy.parseGetCredDefResponse(getCredDefResponse);
};

function checkResponse(response) {
  if (!response) {
    throw new Error(
      "ERROR in 'ensurePreviousRequestApplied' : response is undefined !",
    );
  }
  if (response.op === 'REJECT') {
    throw new Error(
      `ERROR in 'ensurePreviousRequestApplied' : response.op is ${response.op} and must be REPLY. Reason : ${response.reason}`,
    );
  }
  if (response.op !== 'REPLY') {
    throw new Error(
      `ERROR in 'ensurePreviousRequestApplied' : response.op is ${response.op} and must be REPLY`,
    );
  }
  if (!response.result) {
    throw new Error(
      `ERROR in 'ensurePreviousRequestApplied' : response.result is undefined ! response=${JSON.stringify(
        response,
      )}`,
    );
  }
}

const ensureSubmitRequest = async (pool, request) => {
  const response = await indy.submitRequest(pool, request);
  checkResponse(response);
  return response;
};

export const getSchemaFromLedger = async ({ pool, did, schemaId }) => {
  const getSchemaRequest = await indy.buildGetSchemaRequest(did, schemaId);
  const getSchemaResponse = await ensureSubmitRequest(
    pool,
    getSchemaRequest,
  );
  const [, schema] = await indy.parseGetSchemaResponse(getSchemaResponse);
  return schema;
};
export const getCredDefFromLedger = async ({ pool, did, credDefId }) => {
  const getCredDefRequest = await indy.buildGetCredDefRequest(did, credDefId);
  const getCredDefResponse = await ensureSubmitRequest(
    pool,
    getCredDefRequest,
  );
  const [, credDef] = await indy.parseGetCredDefResponse(getCredDefResponse);
  return credDef;
};

export default {
  did,
  getCredDefFromLedger,
  getSchemaFromLedger,
  pool,
  wallet,
  prover,
};
```