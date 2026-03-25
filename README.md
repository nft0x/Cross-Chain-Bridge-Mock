# Cross-Chain-Bridge-Mock
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.20;

contract SimpleBridge {
    event Bridged(address indexed sender, uint256 amount, uint256 dstChainId, address dstAddress);

    function bridge(uint256 amount, uint256 dstChainId, address dstAddress) public payable {
        require(msg.value >= 0.001 ether, "Insufficient bridge fee");
        emit Bridged(msg.sender, amount, dstChainId, dstAddress);
        // In real implementation: lock tokens + call external bridge
    }

    function receiveBridged(address to, uint256 amount) public {
        // Only callable by trusted bridge oracle/relayer in production
        // payable(to).transfer(amount); // example for ETH
    }
}
