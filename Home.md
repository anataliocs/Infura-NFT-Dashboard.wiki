Welcome to the Infura-NFT-Dashboard wiki!

# How to add a new NFT API endpoint

## Step 1:  Expose new REST endpoint in Controller

Update InfuraResource.java with a new REST endpoint

https://github.com/anataliocs/Infura-NFT-Dashboard/blob/main/src/main/java/io/infura/nftdashboard/web/rest/InfuraResource.java

## Step 2:  Add new method for NFT API endpoint in Service layer

Update NftService.java with NFT API endpoint

https://github.com/anataliocs/Infura-NFT-Dashboard/blob/main/src/main/java/io/infura/nftdashboard/service/NftService.java

## Step 3:  Add front-end React tsx page and reducer

Create new folder in: https://github.com/anataliocs/Infura-NFT-Dashboard/tree/main/src/main/webapp/app/modules

Create 3 files:
* index.tsx
* nftendpoint.reducer.ts
* nftendpoint.tsx

Copy and paste from another module and update as needed.

## Step 4:  Add route to dropdown menu

https://github.com/anataliocs/Infura-NFT-Dashboard/blob/main/src/main/webapp/app/shared/layout/menus/restapi.tsx

```
    <MenuItem icon="cogs" to="/nftendpoint">
      NFTs by Collection
    </MenuItem>
```

And that's it!

