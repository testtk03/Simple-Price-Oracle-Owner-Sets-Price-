# Simple-Price-Oracle-Owner-Sets-Price-
Simple Price Oracle (Owner Sets Price)
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.20;

import "@openzeppelin/contracts/access/Ownable.sol";

contract PriceOracle is Ownable {
    uint256 public price;

    function setPrice(uint256 p) public onlyOwner {
        price = p;
    }
}
