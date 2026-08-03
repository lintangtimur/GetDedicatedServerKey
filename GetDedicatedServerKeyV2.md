```
const char* GetDedicatedServerKey_Deprecated_V2(const char* luaInputString)
{
    // ── CHECK 1: must be running on a dedicated server ─────────────
    if (!IsDedicatedServer())
        return "Invalid_NotOnDedicatedServer";

    // ── CHECK 2: must have an active lobby ─────────────────────────
    void* lobbyManager = GetLobbyManagerSingleton();
    void* lobby = lobbyManager->cachedSlot;              // offset +1496
    if (!lobby) {
        lobby = FindLobbySlot_HashFallback(lobbyManager); // offset +2048
        if (!lobby)
            return "Invalid_NoLobby";
    }

    // ── CHECK 3: must have a custom_game_id ──────────────────────
    void* lobbyData = lobby->base;                        // offset +24
    int32_t customGameID = lobbyData->custom_game_id;      // offset +528
    if (customGameID == 0)
        return "Invalid_NoLobbyCustomGameID";

    // ── Load secret key from file, only once (thread-safe cache) ──
    static bool secretKeyLoaded = false;                   // s_SecretKeyLoaded_Depr_V2
    static CUtlString secretKey;                            // s_SecretKeyCUtlString_Depr_V2
    if (!secretKeyLoaded) {
        CUtlBuffer buf;
        bool ok = g_pFullFileSystem->ReadFile(
            "scripts_dedicated/customgamesecretkey.txt",
            "GAME",           // search path
            &buf);
        if (ok)
            secretKey.SetDirect(buf.data, buf.length);
        else
            Assert(false, "bReadCustomGameSecretKey");      // file not found
        secretKeyLoaded = true;
    }

    if (secretKey.IsEmpty())
        return "Invalid_NoSecretKeyFound";

    // ── Final hash: SHA1(input || customGameID || secretKey) ──────
    static char hashHexOutput[41];                          // s_SHA1HashHexBuffer_Depr_V2
    CSHA1 sha;
    sha.Reset();
    sha.Update(luaInputString, strlen(luaInputString));
    sha.Update(&customGameID, 4);
    sha.Update(secretKey.data, secretKey.length);
    sha.Final();
    sha.GetHashHex(hashHexOutput, 256);

    return hashHexOutput;
}
```
