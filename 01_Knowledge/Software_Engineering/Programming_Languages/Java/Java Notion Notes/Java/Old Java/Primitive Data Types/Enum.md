---
modified: 2026-02-17 11:14:49
---
- Example
    
    ```Java
    package com.company.model;
    
    public enum ClothingSize {
        S("Small"), M("Medium"), L("Large");
        private String description;
    	
    // Constructor and String description look options (?)
        ClothingSize(String description) {
            this.description = description;
        }
    
        @Override
        public String toString() {
            return description;
        }
    }
    ```