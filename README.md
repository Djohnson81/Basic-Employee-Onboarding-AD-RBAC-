# Basic Employee Onboarding (AD)(RBAC)

## Problem Statement
* This project is based on a fictional healthcare company called Northstar Medical Group. They hired an outside IT company (an MSP) to manage their user accounts, which worked when they were small but turned into a mess over time. Accounts were added by hand with no structure, so some people had too much access and others didn't have enough. Nothing was documented, and some former employees' accounts stayed active for months. In healthcare, that puts a company at risk of HIPAA violations and serious fines.

## Solution Overview
* My solution was to rebuild Northstar's user account system from scratch in Active Directory. I set up and tested a server with a static IP, made it the Domain Controller, and created a new domain called NMG.com. I then created Organizational Units (OUs) to keep HR, IT, Finance, and Operations separate and organized, with a standard username format (Jane Cooper becomes jcooper@NMG.com). Each department has its own security group, so new users only get the access their role needs (a flat RBAC model). I also worked through a mock support ticket where a user had been given the wrong level of access, and I corrected it by moving them to the right group.

## Video Walkthrough
[Add your video walkthrough link placeholder here. You will record this tomorrow and update this link so visitors can see a live demonstration of your lab environment.]

## Tools Used
* Windows Server
* Active Directory Domain Services
* VirtualBox
* UTM
* RBAC
* GitHub

## Project Timeline
* Day 1: Domain creation and domain controller promotion
* Day 2: Organizational unit and security group design
* Day 3: User provisioning and RBAC implementation
* Day 4: Incident response and resolution (NMG-0047)
* Day 5: Documentation and case study packaging

## Key Accomplishments
* Built NMG.com domain from scratch
* Solved a mock ticket where a user was given incorrect access!
* Provisioned 15 user accounts with consistent naming conventions and attribute standards
* I fully documented my steps end-to-end
