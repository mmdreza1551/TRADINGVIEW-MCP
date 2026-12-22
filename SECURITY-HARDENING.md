# Hardened fork notes

Reviewed upstream commit: 2dc5f6e73591c874a3c511bbd1bc63eed8f15b51 (adhabnr-ux/TRADINGVIEW-MCP).

Changes vs upstream:
- MCP endpoint fails closed: MCP_SECRET mandatory, minimum 32 characters. ?key= auth removed, CORS * removed, health returns status only, body capped 1 MB, JSON-RPC batch capped 10.
- Dangerous tools removed: community, paper trading, portfolios, tv_set_session/tv_login/tv_logout/tv_update_profile. 88 tools remain.
- MCP_READ_ONLY defaults true and hides every write, account tools included.
- Cookies only from Worker secrets TV_SESSIONID/TV_SESSIONID_SIGN. No KV session storage, no password auto-login.
- HTTP client refuses non-https/non-*.tradingview.com URLs, no redirect follow on credentialed requests.
- Workers observability disabled (secret in URL must not be logged). Dependency versions pinned exact.
- .github/workflows/deploy.yml still exists (PAT cannot delete workflows) but is inert: it only runs on push to main or manual dispatch and needs a CLOUDFLARE_API_TOKEN repo secret, which must never be added. Deploy manually from this fork.

Deploy: Cloudflare dashboard > Workers & Pages > Create > Import a repository > this fork. Then Workers > Settings > Variables and Secrets: MCP_SECRET (40+ random chars), TV_SESSIONID, TV_SESSIONID_SIGN. Keep MCP_READ_ONLY=true until writes are deliberately needed. Never put cookies/passwords in chat or GitHub secrets.
