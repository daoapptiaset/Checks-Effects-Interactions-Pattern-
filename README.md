# Checks-Effects-Interactions-Pattern-
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.20;

contract SecureWithdraw {
    mapping(address => uint256) public balances;

    error InsufficientBalance(uint256 requested, uint256 available);

    function deposit() public payable {
        balances[msg.sender] += msg.value;
    }

    function withdraw(uint256 amount) public {
        uint256 userBalance = balances[msg.sender];
        if (userBalance < amount) revert InsufficientBalance(amount, userBalance);

        // Checks-Effects first
        balances[msg.sender] = userBalance - amount;

        // Interactions last
        (bool success, ) = payable(msg.sender).call{value: amount}("");
        require(success, "ETH transfer failed");
    }
}
