# MultiUserBalance.sol
Contract deployed via Web3  MultiUserBalance.sol
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.20;

contract MultiUserBalance {
    mapping(address => uint) public balances;

    function deposit() public payable {
        balances[msg.sender] += msg.value;
    }

    function withdraw(uint _amount) public {
        require(balances[msg.sender] >= _amount, "Not enough");
        balances[msg.sender] -= _amount;
        payable(msg.sender).transfer(_amount);
    }
}
